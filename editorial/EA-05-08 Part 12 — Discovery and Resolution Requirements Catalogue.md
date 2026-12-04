# EA-05-08 — Discovery and Resolution Requirements Catalogue

## Part 12 — Resolver Evidence, Disagreement and Conflict State

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Discovery and Resolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines migration-notice authority boundaries, independently verifiable Resolver output, evidence-based Resolver disagreement handling and permitted conflict responses.

The authoritative source remains `design-notes/08-discovery-and-resolution-model.md`.

---

# 2. Scope

This part covers Sections 31–35 and `REM-08-208` through `REM-08-236`. Section 36 and later Fork requirements are deferred.

---

# 3. Requirements

---

## REL-RES-082

### Title
Independent Verification After Migration Notice

**Level:** Security  
**Normative Keyword:** **MUST**

### Statement

An Application receiving a migration notice **MUST** verify the new Identity Document through an accepted authority path.

### Rationale

The former Provider's notice can trigger discovery but cannot establish destination authority by itself.

### Source
- REM-08-209
- `design-notes/08-discovery-and-resolution-model.md`, Section 31

### Related Invariants
- CI-03
- CI-08
- AI-04
- AI-06

---

## REL-RES-083

### Title
Former-Provider Notice Is Not Ultimate Authority

**Level:** Constitutional  
**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** treat a former Provider's migration notice as ultimate Identity authority.

### Rationale

Treating the former Provider as final authority would preserve the very dependency migration is intended to remove.

### Source
- REM-08-210
- `design-notes/08-discovery-and-resolution-model.md`, Section 31

### Related Invariants
- CI-03
- CI-11
- AI-04
- AI-06

---

## REL-RES-084

### Title
Resolver Service Definition

**Level:** Architectural  
**Normative Keyword:** **MUST**

### Statement

A Resolver Service **MUST** accept a Relay Identifier or Handle and return verifiable resolution information for the input forms it supports.

### Rationale

A Resolver supplies verifiable operational information rather than an opaque assertion that clients must trust.

### Source
- REM-08-211
- `design-notes/08-discovery-and-resolution-model.md`, Section 32

### Related Invariants
- CI-01
- CI-08
- AI-01

---

## REL-RES-085

### Title
Compatible Resolver Choice

**Level:** Application  
**Normative Keyword:** **SHOULD**

### Statement

Applications **SHOULD** be able to choose among compatible Resolver Services.

### Rationale

Resolver choice reduces permanent dependence on one Resolver operator.

### Source
- REM-08-213
- `design-notes/08-discovery-and-resolution-model.md`, Section 32

### Related Invariants
- CI-03
- CI-12
- AI-04

---

## REL-RES-086

### Title
No Required Blind Resolver Trust

**Level:** Security  
**Normative Keyword:** **SHOULD NOT**

### Statement

Applications **SHOULD NOT** be required to trust a Resolver Service blindly.

### Rationale

Resolver output should carry evidence that can be checked independently.

### Source
- REM-08-214
- `design-notes/08-discovery-and-resolution-model.md`, Section 33

### Related Invariants
- CI-08
- AI-01
- AI-06

---

## REL-RES-087

### Title
Resolver Verification Evidence Baseline

**Level:** Interoperability  
**Normative Keyword:** **SHOULD**

### Statement

A Resolver Service **SHOULD** return:

1. a signed Identity Document;
2. a verification chain;
3. Handle proof where applicable;
4. update or Checkpoint evidence; and
5. Resolver observation metadata.

### Rationale

The evidence permits clients to verify identity, authority, naming, update continuity and observation context independently.

### Source
- REM-08-215
- REM-08-216
- REM-08-217
- REM-08-218
- REM-08-219
- `design-notes/08-discovery-and-resolution-model.md`, Section 33

### Related Invariants
- CI-08
- CI-10
- AI-01
- AI-02

---

## REL-RES-088

### Title
Client Verification of Resolver Evidence

**Level:** Application  
**Normative Keyword:** **SHOULD**

### Statement

The Application or Relay SDK **SHOULD** verify Resolver-supplied cryptographic evidence itself.

### Rationale

Client verification reduces the Resolver from a trust authority to an evidence supplier.

### Source
- REM-08-220
- `design-notes/08-discovery-and-resolution-model.md`, Section 33

### Related Invariants
- CI-08
- AI-01
- AI-06

---

## REL-RES-089

### Title
Resolver Disagreement

**Level:** Architectural  
**Normative Keyword:** **MAY**

### Statement

Two compatible Resolver Services **MAY** return different Identity Documents for the same Relay Identity.

### Rationale

Caching, network propagation, recovery, Forks or malicious behaviour can produce divergent observations.

### Source
- REM-08-221
- `design-notes/08-discovery-and-resolution-model.md`, Section 34

### Related Invariants
- CI-08
- CI-10
- AI-01

---

## REL-RES-090

### Title
Resolver Disagreement Evidence Comparison

**Level:** Security  
**Normative Keyword:** **SHOULD**

### Statement

When Resolver Services disagree, the client **SHOULD** compare:

1. Identity Document versions;
2. document ancestry;
3. signatures;
4. Checkpoints;
5. transparency evidence; and
6. observation times.

### Rationale

The comparison exposes authority, history, observation and consistency evidence needed to diagnose divergence.

### Source
- REM-08-223
- REM-08-224
- REM-08-225
- REM-08-226
- REM-08-227
- REM-08-228
- `design-notes/08-discovery-and-resolution-model.md`, Section 34

### Related Invariants
- CI-08
- CI-10
- AI-01
- AI-06

---

## REL-RES-091

### Title
No Arbitrary Disagreement Resolution

**Level:** Security  
**Normative Keyword:** **MUST NOT**

### Statement

Resolver disagreement **MUST NOT** be silently resolved through arbitrary preference.

### Rationale

Silent arbitrary selection can conceal stale, malicious or conflicting authority state.

### Source
- REM-08-229
- `design-notes/08-discovery-and-resolution-model.md`, Section 34

### Related Invariants
- CI-08
- CI-10
- AI-06

---

## REL-RES-092

### Title
Resolution Conflict Status

**Level:** Interoperability  
**Normative Keyword:** **MAY**

### Statement

A Relay Identity **MAY** be marked as having a resolution conflict when conflicting current Identity Documents cannot be reconciled.

### Rationale

An explicit conflict state preserves visibility without pretending one document is authoritative.

### Source
- REM-08-230
- `design-notes/08-discovery-and-resolution-model.md`, Section 35

### Related Invariants
- CI-08
- CI-10
- AI-01

---

## REL-RES-093

### Title
Permitted Resolution Conflict Responses

**Level:** Application  
**Normative Keyword:** **MAY**

### Statement

During an unresolved resolution conflict, an Application **MAY**:

1. allow cautious read-only access;
2. suspend high-authority operations;
3. display a warning;
4. request Controller intervention; or
5. consult additional Resolvers or Witnesses.

### Rationale

Applications may respond proportionately without imposing one mandatory conflict policy on every context.

### Source
- REM-08-232
- REM-08-233
- REM-08-234
- REM-08-235
- REM-08-236
- `design-notes/08-discovery-and-resolution-model.md`, Section 35

### Related Invariants
- CI-08
- CI-10
- AI-01
- AI-06

---

# 4. Non-Normative Material Accounting

`REM-08-208`, `212`, `222` and `231` remain illustrative migration-notice structure, Resolver operators, disagreement causes and conflict labels. No operator, topology, label or response policy is selected.

---

# 5. Consolidation and Traceability Record

All normative identifiers in `REM-08-208`–`236` appear in Source fields. Resolver outputs, disagreement comparisons and conflict responses are consolidated only at shared normative strengths.

---

# 6. Editorial QA

- Coverage: Sections 31–35; `REM-08-208`–`236`.
- Numbering: `REL-RES-082`–`093`, continuous after `REL-RES-081`.
- Migration notices remain evidence, not ultimate authority.
- Resolver output remains independently verifiable.
- Disagreement comparisons remain recommended and arbitrary silent selection prohibited.
- Conflict status and responses remain permissions.
- Non-normative labels and operator examples remain unstandardised.

---

# Editorial Review Notes

This part keeps Resolver disagreement visible and evidence-driven while allowing risk-sensitive conflict responses.

This part is ready for founder review and later catalogue assembly.
