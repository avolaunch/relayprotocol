# EA-05-12 — Provider Compliance Requirements Catalogue

## Part 16 — Provider Exit, Resilience, Policy and Rejection Transparency

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Provider Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part consolidates the verified Provider Compliance requirements for provider exit, resilience, policy and rejection transparency.

The authoritative design source remains `design-notes/12-provider-compliance-model.md`.

---

# 2. Scope

This part covers Sections 76–80 and `REM-12-170–178`. The next source section is deferred.

---

# 3. Requirements

---

## REL-PRV-166

### Title

Published Provider service-exit plan

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

A compliant Provider **MUST** publish a service-exit plan.

### Rationale

This requirement preserves orderly Provider exit, migration access, disappearance resilience, legitimate policy scope and accurate rejection classification.

### Source

- REM-12-170
- `design-notes/12-provider-compliance-model.md`, Sections 76–80

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-PRV-167

### Title

Service-exit plan coverage

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

A Provider service-exit plan **SHOULD** cover:

1. user notice;
2. exports;
3. migrations;
4. API availability;
5. billing closure;
6. recovery copies;
7. transitional resolution;
8. residual deletion; and
9. support channels.

### Rationale

This requirement preserves orderly Provider exit, migration access, disappearance resilience, legitimate policy scope and accurate rejection classification.

### Source

- REM-12-171
- `design-notes/12-provider-compliance-model.md`, Sections 76–80

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-PRV-168

### Title

Reasonable service-retirement notice

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

A Provider **SHOULD** give reasonable notice before discontinuing a service, except where notice is impossible because of:

1. insolvency;
2. an emergency;
3. a legal order; or
4. a severe security Event.

### Rationale

This requirement preserves orderly Provider exit, migration access, disappearance resilience, legitimate policy scope and accurate rejection classification.

### Source

- REM-12-172
- `design-notes/12-provider-compliance-model.md`, Sections 76–80

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-PRV-169

### Title

Migration-access priority during retirement notice

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

A Provider **SHOULD** prioritise migration access during a service-retirement notice period.

### Rationale

This requirement preserves orderly Provider exit, migration access, disappearance resilience, legitimate policy scope and accurate rejection classification.

### Source

- REM-12-173
- `design-notes/12-provider-compliance-model.md`, Sections 76–80

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-PRV-170

### Title

Provider-disappearance resilience

**Level:** Operational

**Normative Keyword:** **SHOULD**

### Statement

A Full Relay Provider **SHOULD** support at least one mechanism that reduces catastrophic dependence on the Provider’s continued existence.

### Rationale

This requirement preserves orderly Provider exit, migration access, disappearance resilience, legitimate policy scope and accurate rejection classification.

### Source

- REM-12-174
- `design-notes/12-provider-compliance-model.md`, Sections 76–80

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-PRV-171

### Title

Provider policy definition and enforcement

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

A Provider **MAY** define and enforce:

1. acceptable-use rules;
2. content restrictions;
3. storage limits;
4. rate limits;
5. legal requirements;
6. payment terms; and
7. regional availability.

### Rationale

This requirement preserves orderly Provider exit, migration access, disappearance resilience, legitimate policy scope and accurate rejection classification.

### Source

- REM-12-175
- `design-notes/12-provider-compliance-model.md`, Sections 76–80

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-PRV-172

### Title

No universal hosting obligation

**Level:** Operational

**Normative Keyword:** **MUST NOT**

### Statement

Relay compliance **MUST NOT** be interpreted as requiring every Provider to host every user or Record.

### Rationale

This requirement preserves orderly Provider exit, migration access, disappearance resilience, legitimate policy scope and accurate rejection classification.

### Source

- REM-12-176
- `design-notes/12-provider-compliance-model.md`, Sections 76–80

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-PRV-173

### Title

Rejection-reason distinction

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

A Provider **MUST** distinguish between:

1. a protocol-invalid operation;
2. Permission failure;
3. security rejection;
4. Provider policy rejection;
5. legal restriction; and
6. service-limit rejection.

### Rationale

This requirement preserves orderly Provider exit, migration access, disappearance resilience, legitimate policy scope and accurate rejection classification.

### Source

- REM-12-177
- `design-notes/12-provider-compliance-model.md`, Sections 76–80

### Related Invariants

- CI-03
- CI-08
- CI-12

---

## REL-PRV-174

### Title

No generic protocol error for distinct rejections

**Level:** Operational

**Normative Keyword:** **SHOULD NOT**

### Statement

Distinct rejection categories **SHOULD NOT** all appear as a generic protocol error.

### Rationale

This requirement preserves orderly Provider exit, migration access, disappearance resilience, legitimate policy scope and accurate rejection classification.

### Source

- REM-12-178
- `design-notes/12-provider-compliance-model.md`, Sections 76–80

### Related Invariants

- CI-03
- CI-08
- CI-12

---

# 4. Non-Normative Material Accounting

User-held recovery exports, independent backup, mirrored Identity Documents, external recovery authority and replicated signed state remain non-normative resilience examples.

No example selects an encoding, algorithm, service implementation, organisational structure or legal classification.

---

# 5. Consolidation and Traceability Record

Every identifier in `REM-12-170–178` appears in a Source field. Source lists, qualifications, permissions, recommendations and prohibitions remain represented without unsupported promotion.

---

# 6. Editorial QA

- Coverage: Sections 76–80; `REM-12-170–178`.
- Numbering: `REL-PRV-166–174`.
- Normative entries: 9.
- Normative keyword strength remains source-faithful.
- Source qualifications and exceptions remain attached to the applicable requirements.
- Non-normative examples remain outside ordinary catalogue numbering.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 16 consolidates its source block without resolving open design choices or importing later sections.

This part is ready for founder review and later canonical assembly.
