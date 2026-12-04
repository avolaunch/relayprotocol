# EA-05-08 — Discovery and Resolution Requirements Catalogue

## Part 11 — Document Versions, Caching, Refresh and Stale Resolution

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Discovery and Resolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines signed document-version protection, optional expiry, cache metadata, refresh triggers and safe recovery from stale Provider resolution.

The authoritative source remains `design-notes/08-discovery-and-resolution-model.md`.

---

# 2. Scope

This part covers Sections 26–30 and verified requirements `REM-08-173` through `REM-08-207`.

Section 31 and later migration-notice requirements are deferred.

---

# 3. Requirements

---

## REL-RES-071

### Title
Monotonic Identity Document Version

**Level:** Architectural  
**Normative Keyword:** **MAY**

### Statement

Identity Documents **MAY** use a monotonically increasing version number.

### Rationale

Increasing versions can assist ordering and stale-document detection without establishing authority by themselves.

### Source
- REM-08-173
- `design-notes/08-discovery-and-resolution-model.md`, Section 26

### Related Invariants
- CI-08
- CI-10
- AI-02

---

## REL-RES-072

### Title
Signed-Chain Version Protection

**Level:** Security  
**Normative Keyword:** **MUST**

### Statement

Identity Document version numbers **MUST** be protected by the signed Identity Document chain.

### Rationale

The signed chain binds version progression to valid authority rather than accepting an unauthenticated counter.

### Source
- REM-08-176
- `design-notes/08-discovery-and-resolution-model.md`, Section 26

### Related Invariants
- CI-08
- CI-10
- AI-02
- AI-06

---

## REL-RES-073

### Title
Larger Version Cannot Override Authority

**Level:** Security  
**Normative Keyword:** **MUST NOT**

### Statement

An attacker-controlled Identity Document **MUST NOT** override legitimate authority merely by presenting a larger version number.

### Rationale

Numeric precedence cannot replace valid signatures, authority and document-chain continuity.

### Source
- REM-08-177
- `design-notes/08-discovery-and-resolution-model.md`, Section 26

### Related Invariants
- CI-08
- CI-10
- AI-06

---

## REL-RES-074

### Title
Optional Document Expiration or Revalidation

**Level:** Architectural  
**Normative Keyword:** **MAY**

### Statement

An Identity Document **MAY** include an expiration or revalidation time.

### Rationale

Profiles may use lifecycle timing where appropriate while the final Relay v0.1 expiry model remains provisional.

### Source
- REM-08-178
- `design-notes/08-discovery-and-resolution-model.md`, Section 27

### Related Invariants
- CI-08
- AI-02

---

## REL-RES-075

### Title
Identity Document Caching

**Level:** Architectural  
**Normative Keyword:** **MAY**

### Statement

Applications and resolvers **MAY** cache Identity Documents.

### Rationale

Caching improves performance but remains subject to freshness, status and verification controls.

### Source
- REM-08-183
- `design-notes/08-discovery-and-resolution-model.md`, Section 28

### Related Invariants
- CI-08
- AI-01

---

## REL-RES-076

### Title
Resolution Cache Metadata

**Level:** Interoperability  
**Normative Keyword:** **SHOULD**

### Statement

A resolution cache **SHOULD** retain:

1. the Relay Identifier;
2. the Identity Document version;
3. the Identity Document hash;
4. the retrieval time;
5. the expiry or refresh time;
6. the verification status; and
7. the source resolver.

### Rationale

The metadata makes cached state attributable, freshness-aware and independently comparable with later resolution.

### Source
- REM-08-184
- REM-08-185
- REM-08-186
- REM-08-187
- REM-08-188
- REM-08-189
- REM-08-190
- `design-notes/08-discovery-and-resolution-model.md`, Section 28

### Related Invariants
- CI-01
- CI-08
- AI-01

---

## REL-RES-077

### Title
Application Resolution Refresh Triggers

**Level:** Application  
**Normative Keyword:** **SHOULD**

### Statement

An Application **SHOULD** refresh resolution when:

1. its cache becomes stale;
2. a request fails;
3. migration is reported;
4. a signature key changes;
5. a high-authority action is about to occur;
6. a security event is received; or
7. the Identity Document advertises a new version.

### Rationale

These events indicate that cached routing or authority information may no longer be safe or current.

### Source
- REM-08-192
- REM-08-193
- REM-08-194
- REM-08-195
- REM-08-196
- REM-08-197
- REM-08-198
- `design-notes/08-discovery-and-resolution-model.md`, Section 29

### Related Invariants
- CI-08
- CI-10
- AI-01
- AI-06

---

## REL-RES-078

### Title
No Indefinite High-Risk Cache Reliance

**Level:** Security  
**Normative Keyword:** **SHOULD NOT**

### Statement

High-risk operations **SHOULD NOT** rely indefinitely on cached resolution information.

### Rationale

Authority, keys, Services or migration state may change while a cache remains locally available.

### Source
- REM-08-199
- `design-notes/08-discovery-and-resolution-model.md`, Section 29

### Related Invariants
- CI-08
- AI-06

---

## REL-RES-079

### Title
Former Provider Signed Migration Notice

**Level:** Architectural  
**Normative Keyword:** **MAY**

### Statement

A former Provider **MAY** return a signed migration notice to assist recovery from stale resolution.

### Rationale

The notice can trigger refresh but remains evidence to verify rather than independent destination authority.

### Source
- REM-08-201
- `design-notes/08-discovery-and-resolution-model.md`, Section 30

### Related Invariants
- CI-03
- CI-08
- AI-04

---

## REL-RES-080

### Title
Post-Migration-Notice Recovery Sequence

**Level:** Application  
**Normative Keyword:** **SHOULD**

### Statement

After receiving a signed migration notice, an Application **SHOULD**:

1. verify the notice;
2. refresh the Identity Document;
3. verify the new Provider against current authority;
4. update its resolution cache; and
5. resume interaction through the new Provider.

### Rationale

The sequence uses the notice as a refresh signal while deriving destination trust from current identity authority.

### Source
- REM-08-202
- REM-08-203
- REM-08-204
- REM-08-205
- REM-08-206
- `design-notes/08-discovery-and-resolution-model.md`, Section 30

### Related Invariants
- CI-03
- CI-08
- AI-01
- AI-04
- AI-06

---

## REL-RES-081

### Title
No Blind Resolution Redirect

**Level:** Security  
**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** follow a resolution redirect without verifying its authority and destination.

### Rationale

A stale or compromised Provider cannot be allowed to redirect an identity to an unauthorised destination.

### Source
- REM-08-207
- `design-notes/08-discovery-and-resolution-model.md`, Section 30

### Related Invariants
- CI-03
- CI-08
- AI-06

---

# 4. Non-Normative and Provisional Material Accounting

- `REM-08-174`, `175`, `179`–`181`, `191` and `200` remain version, expiry, cache and stale-Provider examples or analysis.
- `REM-08-182` remains a **Provisional v0.1 Direction** favouring non-expiring documents with revocation and update status while allowing optional refresh guidance. No final expiry model is selected.

---

# 5. Consolidation and Traceability Record

All normative identifiers in `REM-08-173`–`207` appear in Source fields. The seven cache fields, seven refresh triggers and five recovery steps are consolidated only at their shared normative strengths.

---

# 6. Editorial QA

- Coverage: Sections 26–30; `REM-08-173`–`207`.
- Numbering: `REL-RES-071`–`081`, continuous after `REL-RES-070`.
- Version numbers remain optional but signed-chain protected.
- Expiration and caching remain permissions.
- Cache fields and refresh triggers remain recommendations.
- Migration notices remain evidence requiring verification.
- Redirects cannot be followed blindly.
- The v0.1 expiry preference remains provisional.

---

# Editorial Review Notes

This part permits performance-oriented caching while preserving current authority, freshness and safe migration recovery.

This part is ready for founder review and later catalogue assembly.
