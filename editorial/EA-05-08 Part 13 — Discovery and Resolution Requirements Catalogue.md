# EA-05-08 — Discovery and Resolution Requirements Catalogue

## Part 13 — Identity Forks, Recovery and Root Authority Rotation

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Discovery and Resolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines Identity Document Fork semantics, recovery after Provider disappearance, and Provider-independent Root Authority lifecycle controls.

The authoritative source remains `design-notes/08-discovery-and-resolution-model.md`.

---

# 2. Scope

This part covers Sections 36–40 and `REM-08-237` through `REM-08-264`. Section 41 and later compromised-Root requirements are deferred.

---

# 3. Requirements

---

## REL-RES-094

### Title
Identity Document Fork Definition

**Level:** Architectural  
**Normative Keyword:** **MUST**

### Statement

An Identity Document Fork **MUST** be treated as two valid-looking Identity Documents that reference the same prior Identity Document.

### Rationale

The definition exposes conflicting successors rather than silently treating one as canonical.

### Source
- REM-08-237
- `design-notes/08-discovery-and-resolution-model.md`, Section 36

### Related Invariants
- CI-08
- CI-10
- AI-06

---

## REL-RES-095

### Title
Fork-Resolution Document Evidence

**Level:** Security  
**Normative Keyword:** **SHOULD**

### Statement

Identity-Fork resolution **SHOULD** produce a new Identity Document identifying:

1. the Fork point;
2. the accepted branch;
3. the rejected branch;
4. replacement keys;
5. the resolution reason; and
6. the effective time.

### Rationale

The evidence makes the chosen history, rejected history, authority change and timing explicit.

### Source
- REM-08-242
- REM-08-243
- REM-08-244
- REM-08-245
- REM-08-246
- REM-08-247
- `design-notes/08-discovery-and-resolution-model.md`, Section 37

### Related Invariants
- CI-08
- CI-10
- AI-02
- AI-06

---

## REL-RES-096

### Title
Replacement Publication After Provider Disappearance

**Level:** Constitutional  
**Normative Keyword:** **MUST**

### Statement

If the active Provider disappears, the Controller **MUST** be able to publish a replacement Identity Document.

### Rationale

Provider disappearance cannot permanently strand the Relay Identity or its current Service routing.

### Source
- REM-08-248
- `design-notes/08-discovery-and-resolution-model.md`, Section 38

### Related Invariants
- CI-03
- CI-11
- AI-04
- AI-06

---

## REL-RES-097

### Title
Recovery Identity Document Update Capabilities

**Level:** Architectural  
**Normative Keyword:** **MAY**

### Statement

A recovery Identity Document update **MAY**:

1. point to a new Provider;
2. revoke unavailable Provider keys;
3. replace Repository keys;
4. identify the last recoverable Repository Head;
5. mark data loss where applicable; and
6. supersede previous Service Locations.

### Rationale

The update may restore operational routing, authority and recoverable state while disclosing any continuity limitation.

### Source
- REM-08-249
- REM-08-250
- REM-08-251
- REM-08-252
- REM-08-253
- REM-08-254
- `design-notes/08-discovery-and-resolution-model.md`, Section 38

### Related Invariants
- CI-03
- CI-08
- AI-04
- AI-06

---

## REL-RES-098

### Title
Preconfigured Recovery Authority

**Level:** Security  
**Normative Keyword:** **MUST**

### Statement

Recovery authority **MUST** be defined before Provider failure occurs.

### Rationale

Authority invented only after failure cannot provide a trustworthy recovery path.

### Source
- REM-08-255
- `design-notes/08-discovery-and-resolution-model.md`, Section 38

### Related Invariants
- CI-03
- CI-08
- AI-06

---

## REL-RES-099

### Title
Root Authority

**Level:** Architectural  
**Normative Keyword:** **MAY**

### Statement

Relay **MAY** define a Root Authority for high-authority Identity changes.

### Rationale

A Root Authority can anchor changes that must remain independent of ordinary Provider operation.

### Source
- REM-08-256
- `design-notes/08-discovery-and-resolution-model.md`, Section 39

### Related Invariants
- CI-03
- CI-08
- AI-06

---

## REL-RES-100

### Title
Provider Is Not Sole Default Root Authority

**Level:** Constitutional  
**Normative Keyword:** **SHOULD NOT**

### Statement

The active Provider **SHOULD NOT** be the sole Root Authority by default.

### Rationale

Sole Provider Root Authority would undermine migration, recovery and Provider replacement.

### Source
- REM-08-258
- `design-notes/08-discovery-and-resolution-model.md`, Section 39

### Related Invariants
- CI-03
- CI-11
- AI-04
- AI-06

---

## REL-RES-101

### Title
Root Authority Rotation Preserves Identifier

**Level:** Constitutional  
**Normative Keyword:** **MUST**

### Statement

A Relay Identity **MUST** be able to rotate Root Authority without changing its Relay Identifier.

### Rationale

Authority-key lifecycle changes must not replace the permanent identity.

### Source
- REM-08-259
- `design-notes/08-discovery-and-resolution-model.md`, Section 40

### Related Invariants
- CI-01
- CI-08
- AI-06

---

## REL-RES-102

### Title
Root Rotation Authority

**Level:** Security  
**Normative Keyword:** **SHOULD**

### Statement

Root Authority rotation **SHOULD** require either current Root Authority or valid recovery authority.

### Rationale

Rotation requires an authority path that was valid before the new Root takes effect.

### Source
- REM-08-260
- `design-notes/08-discovery-and-resolution-model.md`, Section 40

### Related Invariants
- CI-08
- AI-06

---

## REL-RES-103

### Title
Signed Root Rotation Update

**Level:** Security  
**Normative Keyword:** **SHOULD**

### Statement

Root Authority rotation **SHOULD** require a signed Identity Document update.

### Rationale

The signed update binds the new authority to verifiable identity history.

### Source
- REM-08-261
- `design-notes/08-discovery-and-resolution-model.md`, Section 40

### Related Invariants
- CI-08
- CI-10
- AI-02

---

## REL-RES-104

### Title
Old Root Authority Retirement

**Level:** Security  
**Normative Keyword:** **SHOULD**

### Statement

Root Authority rotation **SHOULD** explicitly revoke or retire the old Root Authority key.

### Rationale

Explicit lifecycle state prevents the old key from remaining ambiguously authoritative.

### Source
- REM-08-262
- `design-notes/08-discovery-and-resolution-model.md`, Section 40

### Related Invariants
- CI-08
- AI-06

---

## REL-RES-105

### Title
Optional Root Rotation Transition

**Level:** Architectural  
**Normative Keyword:** **MAY**

### Statement

Root Authority rotation **MAY** include a transition period.

### Rationale

A transition period can support controlled rollover without being mandatory for every profile.

### Source
- REM-08-263
- `design-notes/08-discovery-and-resolution-model.md`, Section 40

### Related Invariants
- CI-08
- AI-06

---

## REL-RES-106

### Title
Root Rotation Transparency Evidence

**Level:** Security  
**Normative Keyword:** **SHOULD**

### Statement

Root Authority rotation **SHOULD** publish Witness or Checkpoint evidence where supported.

### Rationale

External evidence can improve detection and auditability of high-authority changes while retaining the source qualification.

### Source
- REM-08-264
- `design-notes/08-discovery-and-resolution-model.md`, Section 40

### Related Invariants
- CI-08
- CI-10
- AI-06

---

# 4. Non-Normative Material Accounting

`REM-08-238`–`241` and `REM-08-257` remain Fork diagrams, causes, risk analysis, resolution options and Root Authority form examples. No Fork authority, quorum, delay or Root form is selected.

---

# 5. Consolidation and Traceability Record

All normative identifiers in `REM-08-237`–`264` appear in Source fields. Fork fields and recovery permissions are consolidated only at shared strengths; “where applicable” and “where supported” remain explicit.

---

# 6. Editorial QA

- Coverage: Sections 36–40; `REM-08-237`–`264`.
- Numbering: `REL-RES-094`–`106`, continuous after `REL-RES-093`.
- Replacement publication and preconfigured recovery authority remain mandatory.
- Recovery actions and transition periods remain optional.
- Fork-resolution and Root-rotation controls remain recommendations.
- Root rotation preserves the Relay Identifier.
- No authority mechanism is selected from non-normative options.

---

# Editorial Review Notes

This part preserves recovery and high-authority key lifecycle without making the active Provider the permanent identity owner.

This part is ready for founder review and later catalogue assembly.
