# EA-05-12 — Provider Compliance Requirements Catalogue

## Part 17 — Suspension, Moderation and Version Negotiation

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Provider Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part consolidates the verified Provider Compliance requirements for suspension, moderation and version negotiation.

The authoritative design source remains `design-notes/12-provider-compliance-model.md`.

---

# 2. Scope

This part covers Sections 81–85 and `REM-12-179–186`. The next source section is deferred.

---

# 3. Requirements

---

## REL-PRV-175

### Title

Accurate Provider-suspension representation

**Level:** Version

**Normative Keyword:** **MUST NOT**

### Statement

A Provider suspension **MUST NOT** be represented as:

1. Identity deletion;
2. cryptographic invalidity;
3. user revocation; or
4. Repository termination,

unless the represented state separately applies.

### Rationale

This requirement preserves accurate suspension, qualified portability, canonical Record integrity, version disclosure and downgrade-safe negotiation.

### Source

- REM-12-179
- `design-notes/12-provider-compliance-model.md`, Sections 81–85

### Related Invariants

- CI-01
- CI-03
- CI-05
- CI-12

---

## REL-PRV-176

### Title

Qualified portability during suspension

**Level:** Version

**Normative Keyword:** **SHOULD**

### Statement

Where technically and legally possible, a suspended Controller **SHOULD** retain access to:

1. Identity metadata;
2. Repository export;
3. migration;
4. lawful Records; and
5. recovery configuration.

### Rationale

This requirement preserves accurate suspension, qualified portability, canonical Record integrity, version disclosure and downgrade-safe negotiation.

### Source

- REM-12-180
- `design-notes/12-provider-compliance-model.md`, Sections 81–85

### Related Invariants

- CI-01
- CI-03
- CI-05
- CI-12

---

## REL-PRV-177

### Title

Lawful and secure suspension restrictions

**Level:** Version

**Normative Keyword:** **MAY**

### Statement

A Provider **MAY** restrict Records or operations that would violate law or security requirements.

### Rationale

This requirement preserves accurate suspension, qualified portability, canonical Record integrity, version disclosure and downgrade-safe negotiation.

### Source

- REM-12-181
- `design-notes/12-provider-compliance-model.md`, Sections 81–85

### Related Invariants

- CI-01
- CI-03
- CI-05
- CI-12

---

## REL-PRV-178

### Title

Provider Record-service refusal

**Level:** Version

**Normative Keyword:** **MAY**

### Statement

A Provider **MAY** refuse to serve a Record.

### Rationale

This requirement preserves accurate suspension, qualified portability, canonical Record integrity, version disclosure and downgrade-safe negotiation.

### Source

- REM-12-182
- `design-notes/12-provider-compliance-model.md`, Sections 81–85

### Related Invariants

- CI-01
- CI-03
- CI-05
- CI-12

---

## REL-PRV-179

### Title

No silent canonical-Record alteration for presentation policy

**Level:** Version

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** silently alter a canonical Record to enforce presentation policy.

### Rationale

This requirement preserves accurate suspension, qualified portability, canonical Record integrity, version disclosure and downgrade-safe negotiation.

### Source

- REM-12-183
- `design-notes/12-provider-compliance-model.md`, Sections 81–85

### Related Invariants

- CI-01
- CI-03
- CI-05
- CI-12

---

## REL-PRV-180

### Title

Provider Manifest version disclosure

**Level:** Version

**Normative Keyword:** **MUST**

### Statement

A Provider Manifest **MUST** list:

1. supported Relay versions;
2. the preferred version;
3. deprecated versions;
4. the minimum security version; and
5. planned end-of-support dates.

### Rationale

This requirement preserves accurate suspension, qualified portability, canonical Record integrity, version disclosure and downgrade-safe negotiation.

### Source

- REM-12-184
- `design-notes/12-provider-compliance-model.md`, Sections 81–85

### Related Invariants

- CI-01
- CI-03
- CI-05
- CI-12

---

## REL-PRV-181

### Title

Safe mutually supported version negotiation

**Level:** Version

**Normative Keyword:** **MUST**

### Statement

A Provider **MUST** negotiate mutually supported Relay versions without unsafe downgrade.

### Rationale

This requirement preserves accurate suspension, qualified portability, canonical Record integrity, version disclosure and downgrade-safe negotiation.

### Source

- REM-12-185
- `design-notes/12-provider-compliance-model.md`, Sections 81–85

### Related Invariants

- CI-01
- CI-03
- CI-05
- CI-12

---

## REL-PRV-182

### Title

No incompatible older interpretation of newer object

**Level:** Version

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** silently interpret a newer Relay object using older incompatible semantics.

### Rationale

This requirement preserves accurate suspension, qualified portability, canonical Record integrity, version disclosure and downgrade-safe negotiation.

### Source

- REM-12-186
- `design-notes/12-provider-compliance-model.md`, Sections 81–85

### Related Invariants

- CI-01
- CI-03
- CI-05
- CI-12

---

# 4. Non-Normative Material Accounting

Withholding service, attaching Provider status, requiring migration, limiting public distribution and preserving a Record for lawful export remain non-normative moderation examples.

No example selects an encoding, algorithm, service implementation, organisational structure or legal classification.

---

# 5. Consolidation and Traceability Record

Every identifier in `REM-12-179–186` appears in a Source field. Source lists, qualifications, permissions, recommendations and prohibitions remain represented without unsupported promotion.

---

# 6. Editorial QA

- Coverage: Sections 81–85; `REM-12-179–186`.
- Numbering: `REL-PRV-175–182`.
- Normative entries: 8.
- Normative keyword strength remains source-faithful.
- Source qualifications and exceptions remain attached to the applicable requirements.
- Non-normative examples remain outside ordinary catalogue numbering.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 17 consolidates its source block without resolving open design choices or importing later sections.

This part is ready for founder review and later canonical assembly.
