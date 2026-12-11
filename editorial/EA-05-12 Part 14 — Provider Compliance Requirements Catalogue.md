# EA-05-12 — Provider Compliance Requirements Catalogue

## Part 14 — Data Minimisation, Confidentiality, Logging and Retention

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Provider Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part consolidates the verified Provider Compliance requirements for data minimisation, confidentiality, logging and retention.

The authoritative design source remains `design-notes/12-provider-compliance-model.md`.

---

# 2. Scope

This part covers Sections 66–70 and `REM-12-152–159`. The next source section is deferred.

---

# 3. Requirements

---

## REL-PRV-148

### Title

Provider data minimisation

**Level:** Privacy

**Normative Keyword:** **SHOULD**

### Statement

A Provider **SHOULD** collect only information necessary for:

1. operating the service;
2. security;
3. billing;
4. legal compliance; and
5. explicitly approved optional features.

### Rationale

This requirement preserves purpose-limited collection, private-Record confidentiality, practical access accountability and transparent retention.

### Source

- REM-12-152
- `design-notes/12-provider-compliance-model.md`, Sections 66–70

### Related Invariants

- CI-06
- CI-10
- CI-12

---

## REL-PRV-149

### Title

No unlimited Provider surveillance entitlement

**Level:** Privacy

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** treat Relay compliance as permission for unlimited Provider surveillance.

### Rationale

This requirement preserves purpose-limited collection, private-Record confidentiality, practical access accountability and transparent retention.

### Source

- REM-12-153
- `design-notes/12-provider-compliance-model.md`, Sections 66–70

### Related Invariants

- CI-06
- CI-10
- CI-12

---

## REL-PRV-150

### Title

Restricted and private Record confidentiality

**Level:** Privacy

**Normative Keyword:** **MUST NOT**

### Statement

Restricted and private Records **MUST NOT** be exposed to:

1. unauthorised Applications;
2. public Indexers;
3. unrelated Provider roles;
4. other customers; or
5. logs without appropriate controls.

### Rationale

This requirement preserves purpose-limited collection, private-Record confidentiality, practical access accountability and transparent retention.

### Source

- REM-12-154
- `design-notes/12-provider-compliance-model.md`, Sections 66–70

### Related Invariants

- CI-06
- CI-10
- CI-12

---

## REL-PRV-151

### Title

Practical sensitive-access logging

**Level:** Privacy

**Normative Keyword:** **SHOULD**

### Statement

Sensitive-data access by Provider personnel or privileged systems **SHOULD** be logged where practical.

### Rationale

This requirement preserves purpose-limited collection, private-Record confidentiality, practical access accountability and transparent retention.

### Source

- REM-12-155
- `design-notes/12-provider-compliance-model.md`, Sections 66–70

### Related Invariants

- CI-06
- CI-10
- CI-12

---

## REL-PRV-152

### Title

Access-log category distinction

**Level:** Privacy

**Normative Keyword:** **SHOULD**

### Statement

A Provider **SHOULD** distinguish:

1. ordinary automated storage access;
2. Application access;
3. administrative access;
4. emergency access; and
5. legal access.

### Rationale

This requirement preserves purpose-limited collection, private-Record confidentiality, practical access accountability and transparent retention.

### Source

- REM-12-156
- `design-notes/12-provider-compliance-model.md`, Sections 66–70

### Related Invariants

- CI-06
- CI-10
- CI-12

---

## REL-PRV-153

### Title

Retention disclosure

**Level:** Privacy

**Normative Keyword:** **MUST**

### Statement

A Provider **MUST** disclose retention for:

1. active Repository data;
2. deleted Records;
3. Blobs;
4. backups;
5. Events;
6. audit logs;
7. migration copies;
8. suspended accounts; and
9. closed accounts.

### Rationale

This requirement preserves purpose-limited collection, private-Record confidentiality, practical access accountability and transparent retention.

### Source

- REM-12-157
- `design-notes/12-provider-compliance-model.md`, Sections 66–70

### Related Invariants

- CI-06
- CI-10
- CI-12

---

## REL-PRV-154

### Title

Operational and legal retention distinction

**Level:** Privacy

**Normative Keyword:** **MUST**

### Statement

A Provider **MUST** distinguish operational retention from legal retention.

### Rationale

This requirement preserves purpose-limited collection, private-Record confidentiality, practical access accountability and transparent retention.

### Source

- REM-12-158
- `design-notes/12-provider-compliance-model.md`, Sections 66–70

### Related Invariants

- CI-06
- CI-10
- CI-12

---

## REL-PRV-155

### Title

Residual-data disclosure

**Level:** Privacy

**Normative Keyword:** **MUST**

### Statement

After migration or account closure, a Provider **MUST** disclose:

1. what data remains;
2. why it remains;
3. where it remains;
4. whether it remains accessible;
5. the planned deletion time; and
6. legal exceptions.

### Rationale

This requirement preserves purpose-limited collection, private-Record confidentiality, practical access accountability and transparent retention.

### Source

- REM-12-159
- `design-notes/12-provider-compliance-model.md`, Sections 66–70

### Related Invariants

- CI-06
- CI-10
- CI-12

---

# 4. Non-Normative Material Accounting

No separate non-normative REM entry occurs in this range. Source-listed purposes, access categories and retention contexts do not prescribe implementation mechanisms.

No example selects an encoding, algorithm, service implementation, organisational structure or legal classification.

---

# 5. Consolidation and Traceability Record

Every identifier in `REM-12-152–159` appears in a Source field. Source lists, qualifications, permissions, recommendations and prohibitions remain represented without unsupported promotion.

---

# 6. Editorial QA

- Coverage: Sections 66–70; `REM-12-152–159`.
- Numbering: `REL-PRV-148–155`.
- Normative entries: 8.
- Normative keyword strength remains source-faithful.
- Source qualifications and exceptions remain attached to the applicable requirements.
- Non-normative examples remain outside ordinary catalogue numbering.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 14 consolidates its source block without resolving open design choices or importing later sections.

This part is ready for founder review and later canonical assembly.
