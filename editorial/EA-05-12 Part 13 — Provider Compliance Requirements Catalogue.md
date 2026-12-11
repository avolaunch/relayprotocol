# EA-05-12 — Provider Compliance Requirements Catalogue

## Part 13 — Incident Response, Recovery, Abuse Prevention and Role Separation

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Provider Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part consolidates the verified Provider Compliance requirements for incident response, recovery, abuse prevention and role separation.

The authoritative design source remains `design-notes/12-provider-compliance-model.md`.

---

# 2. Scope

This part covers Sections 61–65 and `REM-12-142–151`. The next source section is deferred.

---

# 3. Requirements

---

## REL-PRV-138

### Title

Published security contact and incident process

**Level:** Security

**Normative Keyword:** **MUST**

### Statement

A compliant Provider **MUST** publish a security contact and incident process.

### Rationale

This requirement preserves incident transparency, role-contained compromise, strong recovery, reasonable abuse controls and separated multi-role processing.

### Source

- REM-12-142
- `design-notes/12-provider-compliance-model.md`, Sections 61–65

### Related Invariants

- CI-02
- CI-06
- CI-08

---

## REL-PRV-139

### Title

Material-incident disclosure

**Level:** Security

**Normative Keyword:** **SHOULD**

### Statement

Where a material incident affects Relay users, a Provider **SHOULD** disclose:

1. affected services;
2. the affected time period;
3. affected authority;
4. likely impact;
5. required user action;
6. key rotation or revocation; and
7. migration implications.

### Rationale

This requirement preserves incident transparency, role-contained compromise, strong recovery, reasonable abuse controls and separated multi-role processing.

### Source

- REM-12-143
- `design-notes/12-provider-compliance-model.md`, Sections 61–65

### Related Invariants

- CI-02
- CI-06
- CI-08

---

## REL-PRV-140

### Title

Role-separated compromise containment

**Level:** Security

**Normative Keyword:** **SHOULD NOT**

### Statement

Compromise of one Provider or ecosystem role **SHOULD NOT** automatically compromise every role.

### Rationale

This requirement preserves incident transparency, role-contained compromise, strong recovery, reasonable abuse controls and separated multi-role processing.

### Source

- REM-12-144
- `design-notes/12-provider-compliance-model.md`, Sections 61–65

### Related Invariants

- CI-02
- CI-06
- CI-08

---

## REL-PRV-141

### Title

Stronger identity-authority recovery controls

**Level:** Security

**Normative Keyword:** **MUST**

### Statement

Provider-assisted recovery **MUST** use stronger controls than ordinary password reset where recovery can affect Identity authority.

### Rationale

This requirement preserves incident transparency, role-contained compromise, strong recovery, reasonable abuse controls and separated multi-role processing.

### Source

- REM-12-145
- `design-notes/12-provider-compliance-model.md`, Sections 61–65

### Related Invariants

- CI-02
- CI-06
- CI-08

---

## REL-PRV-142

### Title

Recovery safeguard support

**Level:** Security

**Normative Keyword:** **SHOULD**

### Statement

Provider-assisted recovery **SHOULD** support:

1. delay;
2. device notification;
3. secondary approval;
4. an audit Event;
5. key replacement; and
6. emergency revocation.

### Rationale

This requirement preserves incident transparency, role-contained compromise, strong recovery, reasonable abuse controls and separated multi-role processing.

### Source

- REM-12-146
- `design-notes/12-provider-compliance-model.md`, Sections 61–65

### Related Invariants

- CI-02
- CI-06
- CI-08

---

## REL-PRV-143

### Title

Permitted reasonable abuse controls

**Level:** Security

**Normative Keyword:** **MAY**

### Statement

A Provider **MAY** apply reasonable controls against:

1. spam;
2. malware;
3. denial of service;
4. automated scraping abuse;
5. fraudulent Identities;
6. illegal content; and
7. excessive resource use.

### Rationale

This requirement preserves incident transparency, role-contained compromise, strong recovery, reasonable abuse controls and separated multi-role processing.

### Source

- REM-12-147
- `design-notes/12-provider-compliance-model.md`, Sections 61–65

### Related Invariants

- CI-02
- CI-06
- CI-08

---

## REL-PRV-144

### Title

No identity-ownership disguise for abuse controls

**Level:** Security

**Normative Keyword:** **MUST NOT**

### Statement

A Provider’s abuse controls **MUST NOT** be disguised as Provider ownership of an Identity.

### Rationale

This requirement preserves incident transparency, role-contained compromise, strong recovery, reasonable abuse controls and separated multi-role processing.

### Source

- REM-12-148
- `design-notes/12-provider-compliance-model.md`, Sections 61–65

### Related Invariants

- CI-02
- CI-06
- CI-08

---

## REL-PRV-145

### Title

Suspension portability for unaffected lawful data

**Level:** Security

**Normative Keyword:** **SHOULD**

### Statement

Where lawful and possible, a Provider suspension **SHOULD** preserve export or migration capability for unaffected lawful data.

### Rationale

This requirement preserves incident transparency, role-contained compromise, strong recovery, reasonable abuse controls and separated multi-role processing.

### Source

- REM-12-149
- `design-notes/12-provider-compliance-model.md`, Sections 61–65

### Related Invariants

- CI-02
- CI-06
- CI-08

---

## REL-PRV-146

### Title

Multi-role processing separation

**Level:** Security

**Normative Keyword:** **MUST**

### Statement

A multi-role Provider **MUST** separate processing performed as:

1. host;
2. Application;
3. Indexer;
4. AI Service;
5. Backup Provider; and
6. analytics provider.

### Rationale

This requirement preserves incident transparency, role-contained compromise, strong recovery, reasonable abuse controls and separated multi-role processing.

### Source

- REM-12-150
- `design-notes/12-provider-compliance-model.md`, Sections 61–65

### Related Invariants

- CI-02
- CI-06
- CI-08

---

## REL-PRV-147

### Title

No silent secondary-use authority from hosting access

**Level:** Security

**Normative Keyword:** **MUST NOT**

### Statement

Hosting access **MUST NOT** silently authorise optional secondary uses.

### Rationale

This requirement preserves incident transparency, role-contained compromise, strong recovery, reasonable abuse controls and separated multi-role processing.

### Source

- REM-12-151
- `design-notes/12-provider-compliance-model.md`, Sections 61–65

### Related Invariants

- CI-02
- CI-06
- CI-08

---

# 4. Non-Normative Material Accounting

First-party Application, Blob Service, Resolver and support-system compromise scenarios remain non-normative containment examples.

No example selects an encoding, algorithm, service implementation, organisational structure or legal classification.

---

# 5. Consolidation and Traceability Record

Every identifier in `REM-12-142–151` appears in a Source field. Source lists, qualifications, permissions, recommendations and prohibitions remain represented without unsupported promotion.

---

# 6. Editorial QA

- Coverage: Sections 61–65; `REM-12-142–151`.
- Numbering: `REL-PRV-138–147`.
- Normative entries: 10.
- Normative keyword strength remains source-faithful.
- Source qualifications and exceptions remain attached to the applicable requirements.
- Non-normative examples remain outside ordinary catalogue numbering.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 13 consolidates its source block without resolving open design choices or importing later sections.

This part is ready for founder review and later canonical assembly.
