# EA-05-08 — Discovery and Resolution Requirements Catalogue

## Part 14 — Compromised Authority and Service Descriptors

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Discovery and Resolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines resistance to instant compromised-session replacement and the discovery, extensibility, routing and canonical-write rules for Relay Service Descriptors.

The authoritative source remains `design-notes/08-discovery-and-resolution-model.md`.

---

# 2. Scope

This part covers Sections 41–45 and `REM-08-265` through `REM-08-290`. Section 46 and later capability requirements are deferred.

---

# 3. Requirements

---

## REL-RES-107

### Title
No Instant Full-State Replacement From One Session

**Level:** Security  
**Normative Keyword:** **SHOULD NOT**

### Statement

The resolution system **SHOULD NOT** allow an attacker with one compromised session to replace a Relay Identity's complete resolution state instantly.

### Rationale

High-impact authority replacement requires safeguards beyond possession of one compromised session.

### Source
- REM-08-266
- `design-notes/08-discovery-and-resolution-model.md`, Section 41

### Related Invariants
- CI-08
- AI-06

---

## REL-RES-108

### Title
Service Descriptors

**Level:** Architectural  
**Normative Keyword:** **MAY**

### Statement

An Identity Document **MAY** contain one or more Service Descriptors.

### Rationale

Descriptors allow current operational Services to be discovered through the authoritative Identity Document.

### Source
- REM-08-267
- `design-notes/08-discovery-and-resolution-model.md`, Section 42

### Related Invariants
- CI-03
- AI-01

---

## REL-RES-109

### Title
Optional Service Descriptor Information

**Level:** Interoperability  
**Normative Keyword:** **MAY**

### Statement

A Service Descriptor **MAY** include:

1. Service type;
2. endpoint;
3. supported protocol versions;
4. capabilities;
5. priority;
6. region;
7. encryption requirements;
8. status; and
9. expiration.

### Rationale

The information supports routing, negotiation, capability discovery, security and lifecycle decisions without making every field mandatory.

### Source
- REM-08-269
- REM-08-270
- REM-08-271
- REM-08-272
- REM-08-273
- REM-08-274
- REM-08-275
- REM-08-276
- REM-08-277
- `design-notes/08-discovery-and-resolution-model.md`, Section 42

### Related Invariants
- CI-03
- CI-08
- AI-01

---

## REL-RES-110

### Title
Extensible Service-Type Recognition

**Level:** Interoperability  
**Normative Keyword:** **MAY**

### Statement

Relay v0.1 **MAY** recognise Identity, Repository, authorisation, event, Blob, migration, recovery, credential and public-profile Service types, and future Relay versions **MAY** add further Service types.

### Rationale

The baseline supports common operational roles without creating a permanently closed Service vocabulary.

### Source
- REM-08-278
- REM-08-279
- `design-notes/08-discovery-and-resolution-model.md`, Section 43

### Related Invariants
- CI-12
- AI-07

---

## REL-RES-111

### Title
Unknown Service Descriptor Preservation

**Level:** Interoperability  
**Normative Keyword:** **SHOULD**

### Statement

Applications **SHOULD** ignore unknown Service Descriptors for interpretation while preserving them.

### Rationale

Safe non-interpretation combined with preservation supports forward compatibility.

### Source
- REM-08-280
- `design-notes/08-discovery-and-resolution-model.md`, Section 43

### Related Invariants
- CI-12
- AI-07

---

## REL-RES-112

### Title
Multiple Service Endpoints

**Level:** Architectural  
**Normative Keyword:** **MAY**

### Statement

A Relay Service **MAY** expose multiple endpoints.

### Rationale

A Service may need distinct or redundant operational endpoints without becoming multiple identities.

### Source
- REM-08-281
- `design-notes/08-discovery-and-resolution-model.md`, Section 44

### Related Invariants
- CI-03
- AI-01

---

## REL-RES-113

### Title
Multiple-Endpoint Routing Metadata

**Level:** Interoperability  
**Normative Keyword:** **MUST**

### Statement

A multiple-endpoint Service Descriptor **MUST** identify:

1. the authoritative endpoint;
2. read-only endpoints;
3. failover rules;
4. endpoint priority; and
5. health status where available.

### Rationale

Clients need explicit authority, mutability, failover and selection information to route safely.

### Source
- REM-08-283
- REM-08-284
- REM-08-285
- REM-08-286
- REM-08-287
- `design-notes/08-discovery-and-resolution-model.md`, Section 44

### Related Invariants
- CI-03
- CI-08
- AI-01
- AI-06

---

## REL-RES-114

### Title
Canonical Repository Write Service

**Level:** Constitutional  
**Normative Keyword:** **MUST**

### Statement

The Identity Document **MUST** clearly identify which Service may accept canonical Repository writes.

### Rationale

Write authority must remain distinguishable from read-only, replica or backup Services.

### Source
- REM-08-288
- `design-notes/08-discovery-and-resolution-model.md`, Section 45

### Related Invariants
- CI-03
- CI-08
- AI-03

---

## REL-RES-115

### Title
Read-Only Mirror Is Not Canonical Writer

**Level:** Security  
**Normative Keyword:** **MUST NOT**

### Statement

A read-only Repository mirror **MUST NOT** be represented or treated as the canonical write Provider.

### Rationale

Replica availability cannot confer canonical mutation authority.

### Source
- REM-08-289
- `design-notes/08-discovery-and-resolution-model.md`, Section 45

### Related Invariants
- CI-03
- CI-08
- AI-03
- AI-06

---

# 4. Non-Normative Material Accounting

`REM-08-265`, `268`, `282` and `290` remain compromised-Root recovery options, illustrative descriptor JSON, endpoint-role examples and an authority-label example. No recovery mechanism, schema, role vocabulary or literal label is selected.

---

# 5. Consolidation and Traceability Record

All normative identifiers in `REM-08-265`–`290` appear in Source fields. Optional descriptor fields, Service types and mandatory endpoint metadata retain their respective shared strengths and qualifications.

---

# 6. Editorial QA

- Coverage: Sections 41–45; `REM-08-265`–`290`.
- Numbering: `REL-RES-107`–`115`, continuous after `REL-RES-106`.
- Compromised-session resistance remains recommended.
- Descriptor fields, Service types and multiple endpoints remain permissions.
- Unknown descriptors are ignored for interpretation but preserved.
- Endpoint authority metadata remains mandatory.
- Read-only mirrors cannot become canonical writers.

---

# Editorial Review Notes

This part makes Service discovery extensible while preserving explicit endpoint and Repository write authority.

This part is ready for founder review and later catalogue assembly.
