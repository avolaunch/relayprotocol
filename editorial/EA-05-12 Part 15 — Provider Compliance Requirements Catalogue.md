# EA-05-12 — Provider Compliance Requirements Catalogue

## Part 15 — Optional Processing, Availability, Backup and Data-Loss Disclosure

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Provider Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part consolidates the verified Provider Compliance requirements for optional processing, availability, backup and data-loss disclosure.

The authoritative design source remains `design-notes/12-provider-compliance-model.md`.

---

# 2. Scope

This part covers Sections 71–75 and `REM-12-160–169`. The next source section is deferred.

---

# 3. Requirements

---

## REL-PRV-156

### Title

Optional-processing declaration and authorisation

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

An optional Provider service **MUST** be separately declared and authorised where required.

### Rationale

This requirement preserves separately authorised optional processing, truthful service state, safe failure handling, documented recovery and transparent data loss.

### Source

- REM-12-160
- `design-notes/12-provider-compliance-model.md`, Sections 71–75

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-PRV-157

### Title

Meaningful declared-role service status

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

A Provider **MUST** expose meaningful service status for its declared roles.

### Rationale

This requirement preserves separately authorised optional processing, truthful service state, safe failure handling, documented recovery and transparent data loss.

### Source

- REM-12-161
- `design-notes/12-provider-compliance-model.md`, Sections 71–75

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-PRV-158

### Title

No unavailable-Repository Identity erasure

**Level:** Operational

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** represent an unavailable Repository as a nonexistent Identity.

### Rationale

This requirement preserves separately authorised optional processing, truthful service state, safe failure handling, documented recovery and transparent data loss.

### Source

- REM-12-162
- `design-notes/12-provider-compliance-model.md`, Sections 71–75

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-PRV-159

### Title

Read-only preference during partial failure

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

When possible, a Provider experiencing partial failure **SHOULD** prefer read-only operation over serving inconsistent writes.

### Rationale

This requirement preserves separately authorised optional processing, truthful service state, safe failure handling, documented recovery and transparent data loss.

### Source

- REM-12-163
- `design-notes/12-provider-compliance-model.md`, Sections 71–75

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-PRV-160

### Title

Clearly identified Repository Head during read-only operation

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

During read-only operation, the Repository Head **MUST** remain clearly identified.

### Rationale

This requirement preserves separately authorised optional processing, truthful service state, safe failure handling, documented recovery and transparent data loss.

### Source

- REM-12-164
- `design-notes/12-provider-compliance-model.md`, Sections 71–75

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-PRV-161

### Title

Full Relay Provider backup and recovery process

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

A Full Relay Provider **MUST** maintain a documented backup and recovery process.

### Rationale

This requirement preserves separately authorised optional processing, truthful service state, safe failure handling, documented recovery and transparent data loss.

### Source

- REM-12-165
- `design-notes/12-provider-compliance-model.md`, Sections 71–75

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-PRV-162

### Title

Backup and recovery process content

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

A Full Relay Provider’s backup and recovery process **SHOULD** define:

1. backup frequency;
2. verification;
3. geographic or infrastructure separation;
4. recovery-point objectives;
5. recovery-time objectives;
6. user-held recovery-export support; and
7. test frequency.

### Rationale

This requirement preserves separately authorised optional processing, truthful service state, safe failure handling, documented recovery and transparent data loss.

### Source

- REM-12-166
- `design-notes/12-provider-compliance-model.md`, Sections 71–75

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-PRV-163

### Title

Profile-specific recovery performance thresholds

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

Exact backup and recovery performance thresholds **MAY** be profile-specific.

### Rationale

This requirement preserves separately authorised optional processing, truthful service state, safe failure handling, documented recovery and transparent data loss.

### Source

- REM-12-167
- `design-notes/12-provider-compliance-model.md`, Sections 71–75

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-PRV-164

### Title

Accepted-data loss disclosure

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

If a Provider loses accepted Repository data, it **MUST** disclose:

1. the last verified Repository Head;
2. the affected Commit range;
3. affected Blobs;
4. the recovery source;
5. restoration status; and
6. possible migration consequences.

### Rationale

This requirement preserves separately authorised optional processing, truthful service state, safe failure handling, documented recovery and transparent data loss.

### Source

- REM-12-168
- `design-notes/12-provider-compliance-model.md`, Sections 71–75

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-PRV-165

### Title

No silent incomplete rollback presentation

**Level:** Operational

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** silently restore an older Repository state and present it as complete.

### Rationale

This requirement preserves separately authorised optional processing, truthful service state, safe failure handling, documented recovery and transparent data loss.

### Source

- REM-12-169
- `design-notes/12-provider-compliance-model.md`, Sections 71–75

### Related Invariants

- CI-03
- CI-08
- CI-12

---

# 4. Non-Normative Material Accounting

Recommendations, advertising, analytics, AI assistance, public indexing, training and cross-service personalisation remain illustrative optional services. Available, degraded, read-only, migrating, suspended, unavailable, retiring and terminated remain illustrative service states.

No example selects an encoding, algorithm, service implementation, organisational structure or legal classification.

---

# 5. Consolidation and Traceability Record

Every identifier in `REM-12-160–169` appears in a Source field. Source lists, qualifications, permissions, recommendations and prohibitions remain represented without unsupported promotion.

---

# 6. Editorial QA

- Coverage: Sections 71–75; `REM-12-160–169`.
- Numbering: `REL-PRV-156–165`.
- Normative entries: 10.
- Normative keyword strength remains source-faithful.
- Source qualifications and exceptions remain attached to the applicable requirements.
- Non-normative examples remain outside ordinary catalogue numbering.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 15 consolidates its source block without resolving open design choices or importing later sections.

This part is ready for founder review and later canonical assembly.
