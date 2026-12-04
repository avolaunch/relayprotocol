# EA-05-08 — Discovery and Resolution Requirements Catalogue

## Part 21 — Migration Resolution, Failover and Resolver Bootstrap

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Discovery and Resolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines migration cutover resolution, failover authority, resolution without instant global consensus, and replaceable resolver bootstrap.

The authoritative source remains `design-notes/08-discovery-and-resolution-model.md`.

---

# 2. Scope

This part covers Sections 76–80 and `REM-08-420` through `REM-08-447`. Section 81 and later registry requirements are deferred.

---

# 3. Requirements

---

## REL-RES-197

### Title
Migration Status Exposure

**Level:** Interoperability  
**Normative Keyword:** **MAY**

### Statement

During migration, the Identity Document or resolution result **MAY** expose migration status.

### Rationale

Status can help clients interpret a migration without standardising a fixed vocabulary.

### Source
- REM-08-420
- `design-notes/08-discovery-and-resolution-model.md`, Section 76

### Related Invariants
- CI-05
- AI-02

---

## REL-RES-198

### Title
Avoid High-Risk Long-Running Operations During Uncertain Cutover

**Level:** Application  
**Normative Keyword:** **SHOULD**

### Statement

Applications **SHOULD** avoid initiating high-risk, long-running operations during uncertain migration-cutover states.

### Rationale

Uncertain authority and routing during cutover can make long-running high-risk operations unsafe.

### Source
- REM-08-422
- `design-notes/08-discovery-and-resolution-model.md`, Section 76

### Related Invariants
- CI-05
- CI-08
- AI-02
- AI-06

---

## REL-RES-199

### Title
Policy-Governed Reads During Migration

**Level:** Portability  
**Normative Keyword:** **MAY**

### Statement

During migration, read operations **MAY** continue according to the applicable migration policy.

### Rationale

Read continuity remains a policy-qualified permission rather than an unconditional guarantee.

### Source
- REM-08-423
- `design-notes/08-discovery-and-resolution-model.md`, Section 76

### Related Invariants
- CI-05
- AI-02

---

## REL-RES-200

### Title
Source Authority Until Activation

**Level:** Constitutional  
**Normative Keyword:** **MUST**

### Statement

During migration, the source Provider **MUST** remain authoritative until destination activation.

### Rationale

The activation boundary prevents ambiguous or premature transfer of authority.

### Source
- REM-08-424
- `design-notes/08-discovery-and-resolution-model.md`, Section 77

### Related Invariants
- CI-03
- CI-05
- AI-02

---

## REL-RES-201

### Title
Destination Test Mode Before Activation

**Level:** Portability  
**Normative Keyword:** **MAY**

### Statement

During migration, the destination Provider **MAY** be available in test mode before activation.

### Rationale

Testing can establish readiness without granting canonical authority.

### Source
- REM-08-425
- `design-notes/08-discovery-and-resolution-model.md`, Section 77

### Related Invariants
- CI-05
- AI-02

---

## REL-RES-202

### Title
Identity Document Migration Metadata

**Level:** Interoperability  
**Normative Keyword:** **MAY**

### Statement

During migration, the Identity Document **MAY** include migration metadata.

### Rationale

Optional metadata can support safe client behaviour across cutover.

### Source
- REM-08-426
- `design-notes/08-discovery-and-resolution-model.md`, Section 77

### Related Invariants
- CI-05
- CI-08
- AI-02

---

## REL-RES-203

### Title
Canonical Writes Before Activation

**Level:** Portability  
**Normative Keyword:** **MUST**

### Statement

Before destination activation, applications **MUST** continue using the source Provider for canonical writes.

### Rationale

Canonical writes remain with the currently authoritative Provider until cutover.

### Source
- REM-08-427
- `design-notes/08-discovery-and-resolution-model.md`, Section 77

### Related Invariants
- CI-03
- CI-05
- AI-02

---

## REL-RES-204

### Title
Post-Activation Destination Routing

**Level:** Interoperability  
**Normative Keyword:** **MUST**

### Statement

After destination activation, the new Identity Document **MUST** point to the destination Provider.

### Rationale

The authoritative document must reflect the completed cutover.

### Source
- REM-08-428
- `design-notes/08-discovery-and-resolution-model.md`, Section 77

### Related Invariants
- CI-03
- CI-05
- AI-02

---

## REL-RES-205

### Title
No Premature Destination Writes

**Level:** Security  
**Normative Keyword:** **MUST NOT**

### Statement

A resolver **MUST NOT** direct writes to the destination Provider before destination activation.

### Rationale

Premature routing would violate the migration authority boundary.

### Source
- REM-08-429
- `design-notes/08-discovery-and-resolution-model.md`, Section 77

### Related Invariants
- CI-03
- CI-05
- AI-02
- AI-06

---

## REL-RES-206

### Title
Read-Only or Emergency Failover Service

**Level:** Resilience  
**Normative Keyword:** **MAY**

### Statement

A Relay Identity **MAY** define a read-only or emergency failover Service.

### Rationale

An explicitly defined failover can support continuity without automatic authority transfer.

### Source
- REM-08-430
- `design-notes/08-discovery-and-resolution-model.md`, Section 78

### Related Invariants
- CI-03
- CI-08
- AI-06

---

## REL-RES-207

### Title
Failover Service Metadata

**Level:** Security  
**Normative Keyword:** **MUST**

### Statement

For a failover Service, the Identity Document **MUST** specify:

1. the Service role;
2. the activation condition;
3. whether the failover Service may accept writes;
4. how activation is authorised; and
5. the freshness of replicated state.

### Rationale

Complete metadata makes failover scope, authority and data freshness verifiable.

### Source
- REM-08-431
- REM-08-432
- REM-08-433
- REM-08-434
- REM-08-435
- `design-notes/08-discovery-and-resolution-model.md`, Section 78

### Related Invariants
- CI-03
- CI-08
- AI-06

---

## REL-RES-208

### Title
No Unauthorised Automatic Canonical Failover

**Level:** Constitutional  
**Normative Keyword:** **MUST NOT**

### Statement

A backup endpoint **MUST NOT** become canonical automatically without valid authority.

### Rationale

Availability mechanisms cannot create authority.

### Source
- REM-08-436
- `design-notes/08-discovery-and-resolution-model.md`, Section 78

### Related Invariants
- CI-03
- CI-08
- AI-06

---

## REL-RES-209

### Title
No Instant Worldwide Resolver Consensus Requirement

**Level:** Architectural  
**Normative Keyword:** **MUST NOT**

### Statement

Relay **MUST NOT** require every resolver worldwide to agree instantly.

### Rationale

Resolution is designed for verifiable distributed propagation rather than synchronous global consensus.

### Source
- REM-08-437
- `design-notes/08-discovery-and-resolution-model.md`, Section 79

### Related Invariants
- CI-08
- CI-12
- AI-01

---

## REL-RES-210

### Title
Resolution Guarantees Without Global Consensus

**Level:** Security  
**Normative Keyword:** **MUST**

### Statement

Resolution without global consensus **MUST**:

1. use signed Identity Documents;
2. use verifiable Identity Document update chains;
3. make conflicting resolution state detectable;
4. be authority based; and
5. provide eventual propagation of valid updates.

### Rationale

These guarantees replace instant agreement with verifiable authority, conflict detection and convergence.

### Source
- REM-08-438
- REM-08-439
- REM-08-440
- REM-08-441
- REM-08-442
- `design-notes/08-discovery-and-resolution-model.md`, Section 79

### Related Invariants
- CI-03
- CI-08
- CI-12
- AI-06

---

## REL-RES-211

### Title
Temporary Stale Resolution Results

**Level:** Architectural  
**Normative Keyword:** **MAY**

### Statement

Resolution **MAY** temporarily return stale results.

### Rationale

Temporary staleness is compatible with eventual propagation when conflicts and authority remain verifiable.

### Source
- REM-08-443
- `design-notes/08-discovery-and-resolution-model.md`, Section 79

### Related Invariants
- CI-08
- CI-12
- AI-01

---

## REL-RES-212

### Title
No Undetectable Arbitrary Reassignment

**Level:** Security  
**Normative Keyword:** **SHOULD NOT**

### Statement

Relay resolution **SHOULD NOT** permit undetectable arbitrary identity reassignment.

### Rationale

Temporary staleness must not conceal arbitrary changes in identity authority.

### Source
- REM-08-444
- `design-notes/08-discovery-and-resolution-model.md`, Section 79

### Related Invariants
- CI-01
- CI-08
- AI-06

---

## REL-RES-213

### Title
Practical Resolver Replacement

**Level:** Application  
**Normative Keyword:** **SHOULD**

### Statement

An application **SHOULD** allow resolver replacement where practical.

### Rationale

Replaceability reduces persistent dependency while retaining the source qualification.

### Source
- REM-08-446
- `design-notes/08-discovery-and-resolution-model.md`, Section 80

### Related Invariants
- CI-05
- CI-12
- AI-02

---

## REL-RES-214

### Title
No Permanently Mandatory Single Resolver

**Level:** Ecosystem  
**Normative Keyword:** **SHOULD**

### Statement

No single resolver **SHOULD** be permanently mandatory for Relay resolution.

### Rationale

Resolver diversity supports decentralisation and resilience.

### Source
- REM-08-447
- `design-notes/08-discovery-and-resolution-model.md`, Section 80

### Related Invariants
- CI-05
- CI-12
- AI-02

---

# 4. Non-Normative Material Accounting

`REM-08-421` and `445` remain illustrative migration-status labels and resolver-bootstrap methods. No migration-state vocabulary, failover implementation, global-consensus mechanism or bootstrap method is selected.

---

# 5. Consolidation and Traceability Record

All normative identifiers in `REM-08-420`–`447` appear in Source fields. The five failover metadata requirements and five no-global-consensus guarantees are consolidated into complete enumerations; all migration authority transitions remain independently traceable.

---

# 6. Editorial QA

- Coverage: Sections 76–80; `REM-08-420`–`447`.
- Numbering: `REL-RES-197`–`214`, continuous after `REL-RES-196`.
- “According to the applicable migration policy,” “before destination activation” and “where practical” remain explicit.
- Source authority and canonical-write routing remain fixed across activation.
- All five failover metadata items remain represented.
- Backup endpoints cannot become canonical without valid authority.
- All five distributed-resolution guarantees remain represented.
- Resolver bootstrap preserves replacement and diversity.
- Both non-normative entries remain outside the catalogue.

---

# Editorial Review Notes

This part keeps migration, failover and distributed resolution operationally flexible while fixing their authority and verification boundaries.

This part is ready for founder review and later catalogue assembly.
