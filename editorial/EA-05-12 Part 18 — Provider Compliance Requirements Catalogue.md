# EA-05-12 — Provider Compliance Requirements Catalogue

## Part 18 — Deprecation, Extensions and Conformance Environments

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Provider Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part consolidates the verified Provider Compliance requirements for deprecation, extensions and conformance environments.

The authoritative design source remains `design-notes/12-provider-compliance-model.md`.

---

# 2. Scope

This part covers Sections 86–90 and `REM-12-187–195`. The next source section is deferred.

---

# 3. Requirements

---

## REL-PRV-183

### Title

Version-deprecation transition measures

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

Before ending support for a Relay version, a Provider **SHOULD**:

1. publish notice;
2. provide migration guidance;
3. maintain export access;
4. identify affected Schemas and Applications; and
5. provide a reasonable transition path.

### Rationale

This requirement preserves backward-compatible retirement, distinguishable extensions, conformance participation and production-relevant validation.

### Source

- REM-12-187
- `design-notes/12-provider-compliance-model.md`, Sections 86–90

### Related Invariants

- CI-08
- CI-09
- CI-11
- CI-12

---

## REL-PRV-184

### Title

No deletion justification from ended active support

**Level:** Conformance

**Normative Keyword:** **MUST NOT**

### Statement

Ending active support for an old Schema or Relay version **MUST NOT** justify deleting valid user Records.

### Rationale

This requirement preserves backward-compatible retirement, distinguishable extensions, conformance participation and production-relevant validation.

### Source

- REM-12-188
- `design-notes/12-provider-compliance-model.md`, Sections 86–90

### Related Invariants

- CI-08
- CI-09
- CI-11
- CI-12

---

## REL-PRV-185

### Title

Preserve or export unsupported valid Records

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

A Provider **SHOULD** preserve or export valid Records even where it can no longer fully operate them.

### Rationale

This requirement preserves backward-compatible retirement, distinguishable extensions, conformance participation and production-relevant validation.

### Source

- REM-12-189
- `design-notes/12-provider-compliance-model.md`, Sections 86–90

### Related Invariants

- CI-08
- CI-09
- CI-11
- CI-12

---

## REL-PRV-186

### Title

Provider-extension properties

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A Provider-specific extension **MUST** be:

1. namespaced;
2. documented;
3. optional where possible;
4. preserved during export; and
5. distinguishable from core Relay behaviour.

### Rationale

This requirement preserves backward-compatible retirement, distinguishable extensions, conformance participation and production-relevant validation.

### Source

- REM-12-190
- `design-notes/12-provider-compliance-model.md`, Sections 86–90

### Related Invariants

- CI-08
- CI-09
- CI-11
- CI-12

---

## REL-PRV-187

### Title

No proprietary extension represented as Relay core

**Level:** Conformance

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** represent a proprietary extension as part of Relay core.

### Rationale

This requirement preserves backward-compatible retirement, distinguishable extensions, conformance participation and production-relevant validation.

### Source

- REM-12-191
- `design-notes/12-provider-compliance-model.md`, Sections 86–90

### Related Invariants

- CI-08
- CI-09
- CI-11
- CI-12

---

## REL-PRV-188

### Title

Relevant conformance-suite participation

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A Provider claiming Relay compliance **MUST** run or submit to the relevant conformance suite.

### Rationale

This requirement preserves backward-compatible retirement, distinguishable extensions, conformance participation and production-relevant validation.

### Source

- REM-12-192
- `design-notes/12-provider-compliance-model.md`, Sections 86–90

### Related Invariants

- CI-08
- CI-09
- CI-11
- CI-12

---

## REL-PRV-189

### Title

Practical Provider test environment

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

A Provider **SHOULD** expose a test or sandbox environment where practical.

### Rationale

This requirement preserves backward-compatible retirement, distinguishable extensions, conformance participation and production-relevant validation.

### Source

- REM-12-193
- `design-notes/12-provider-compliance-model.md`, Sections 86–90

### Related Invariants

- CI-08
- CI-09
- CI-11
- CI-12

---

## REL-PRV-190

### Title

Test-environment capability support

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

A Provider test environment **SHOULD** support:

1. disposable Identities;
2. test migrations;
3. test Applications;
4. test Events;
5. failure simulation; and
6. Schema fixtures.

### Rationale

This requirement preserves backward-compatible retirement, distinguishable extensions, conformance participation and production-relevant validation.

### Source

- REM-12-194
- `design-notes/12-provider-compliance-model.md`, Sections 86–90

### Related Invariants

- CI-08
- CI-09
- CI-11
- CI-12

---

## REL-PRV-191

### Title

No sandbox-only proof of production compliance

**Level:** Conformance

**Normative Keyword:** **MUST NOT**

### Statement

Sandbox behaviour **MUST NOT** be represented as proof that production is Relay-compliant without production-relevant validation.

### Rationale

This requirement preserves backward-compatible retirement, distinguishable extensions, conformance participation and production-relevant validation.

### Source

- REM-12-195
- `design-notes/12-provider-compliance-model.md`, Sections 86–90

### Related Invariants

- CI-08
- CI-09
- CI-11
- CI-12

---

# 4. Non-Normative Material Accounting

Identifier preservation, unknown-Schema preservation, Record round-trip, Commit verification, export completeness, migration, revocation enforcement, Event-gap recovery, fork detection, Application replacement and source-token invalidation remain non-normative examples of possible tests.

No example selects an encoding, algorithm, service implementation, organisational structure or legal classification.

---

# 5. Consolidation and Traceability Record

Every identifier in `REM-12-187–195` appears in a Source field. Source lists, qualifications, permissions, recommendations and prohibitions remain represented without unsupported promotion.

---

# 6. Editorial QA

- Coverage: Sections 86–90; `REM-12-187–195`.
- Numbering: `REL-PRV-183–191`.
- Normative entries: 9.
- Normative keyword strength remains source-faithful.
- Source qualifications and exceptions remain attached to the applicable requirements.
- Non-normative examples remain outside ordinary catalogue numbering.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 18 consolidates its source block without resolving open design choices or importing later sections.

This part is ready for founder review and later canonical assembly.
