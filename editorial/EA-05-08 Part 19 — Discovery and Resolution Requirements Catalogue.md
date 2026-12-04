# EA-05-08 — Discovery and Resolution Requirements Catalogue

## Part 19 — Resolver Security, Transparency and Bulk Resolution

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Discovery and Resolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines resolver threat protections and operational transparency, resolver-response provenance, privacy-preserving transparency, portability-safe rate limiting, resolver diversity and bulk-resolution verification.

The authoritative source remains `design-notes/08-discovery-and-resolution-model.md`.

---

# 2. Scope

This part covers Sections 66–70 and `REM-08-374` through `REM-08-401`. Section 71 and later blocking requirements are deferred.

---

# 3. Requirements

---

## REL-RES-170

### Title
Resolver Threat Protection

**Level:** Security  
**Normative Keyword:** **SHOULD**

### Statement

A resolver **SHOULD** protect against:

1. forged documents;
2. cache poisoning;
3. replay of old documents;
4. downgrade attacks;
5. malicious redirects;
6. denial-of-service attacks;
7. inconsistent responses;
8. privacy leakage; and
9. Relay Identifier enumeration abuse.

### Rationale

The combined controls define the resolver security envelope without prescribing an implementation.

### Source
- REM-08-374
- REM-08-375
- REM-08-376
- REM-08-377
- REM-08-378
- REM-08-379
- REM-08-380
- REM-08-381
- REM-08-382
- `design-notes/08-discovery-and-resolution-model.md`, Section 66

### Related Invariants
- CI-08
- CI-09
- AI-06

---

## REL-RES-171

### Title
Resolver Operational Publication

**Level:** Service  
**Normative Keyword:** **SHOULD**

### Statement

A resolver **SHOULD** publish:

1. its supported resolution methods;
2. its caching policy;
3. its audit policy;
4. its signing keys;
5. an incident contact; and
6. its availability status.

### Rationale

Published operational information supports interoperability, authentication, accountability and incident response.

### Source
- REM-08-383
- REM-08-384
- REM-08-385
- REM-08-386
- REM-08-387
- REM-08-388
- `design-notes/08-discovery-and-resolution-model.md`, Section 66

### Related Invariants
- CI-08
- AI-01
- AI-06

---

## REL-RES-172

### Title
Signed Resolver Response

**Level:** Security  
**Normative Keyword:** **MAY**

### Statement

A resolver **MAY** sign its response.

### Rationale

A response signature can provide resolver provenance and accountability.

### Source
- REM-08-389
- `design-notes/08-discovery-and-resolution-model.md`, Section 67

### Related Invariants
- CI-08
- AI-06

---

## REL-RES-173

### Title
Resolver-Signature Provenance

**Level:** Security  
**Normative Keyword:** **MUST**

### Statement

A valid resolver-response signature **MUST** establish which resolver provided the result.

### Rationale

The signature's proof semantics are limited to resolver provenance.

### Source
- REM-08-390
- `design-notes/08-discovery-and-resolution-model.md`, Section 67

### Related Invariants
- CI-03
- CI-08
- AI-06

---

## REL-RES-174

### Title
Primary Verification of Enclosed Identity Evidence

**Level:** Application  
**Normative Keyword:** **SHOULD**

### Statement

An application **SHOULD** primarily verify the identity evidence enclosed in a resolver response.

### Rationale

Resolver provenance does not replace verification of the authoritative identity evidence.

### Source
- REM-08-391
- `design-notes/08-discovery-and-resolution-model.md`, Section 67

### Related Invariants
- CI-03
- CI-08
- AI-06

---

## REL-RES-175

### Title
Independent-Resolver Transparency

**Level:** Service  
**Normative Keyword:** **MAY**

### Statement

An independent resolver **MAY** publish transparency information.

### Rationale

Independent observations can help detect conflicts and inconsistent resolver behaviour.

### Source
- REM-08-393
- `design-notes/08-discovery-and-resolution-model.md`, Section 68

### Related Invariants
- CI-08
- AI-06

---

## REL-RES-176

### Title
Transparency Privacy Minimisation

**Level:** Privacy  
**Normative Keyword:** **SHOULD NOT**

### Statement

Resolver transparency information **SHOULD NOT** expose private identity details unnecessarily.

### Rationale

Transparency must not create avoidable privacy leakage.

### Source
- REM-08-395
- `design-notes/08-discovery-and-resolution-model.md`, Section 68

### Related Invariants
- CI-04
- CI-09
- AI-05

---

## REL-RES-177

### Title
Public-Resolution Rate Limits

**Level:** Operational  
**Normative Keyword:** **MAY**

### Statement

Public resolution Services **MAY** impose rate limits to prevent abuse.

### Rationale

Rate limiting can protect public infrastructure when it remains compatible with portability.

### Source
- REM-08-396
- `design-notes/08-discovery-and-resolution-model.md`, Section 69

### Related Invariants
- CI-08
- AI-01

---

## REL-RES-178

### Title
Portability-Safe Rate Limiting

**Level:** Constitutional  
**Normative Keyword:** **MUST NOT**

### Statement

Resolution rate limiting **MUST NOT** make basic identity portability dependent on expensive proprietary access.

### Rationale

Abuse controls cannot become economic or proprietary lock-in.

### Source
- REM-08-397
- `design-notes/08-discovery-and-resolution-model.md`, Section 69

### Related Invariants
- CI-05
- CI-12
- AI-02

---

## REL-RES-179

### Title
Diverse Resolution Paths

**Level:** Ecosystem  
**Normative Keyword:** **SHOULD**

### Statement

The Relay ecosystem **SHOULD** permit local resolvers, multiple public resolvers, Provider-operated resolvers, cached verified documents and direct identity discovery.

### Rationale

Diverse paths reduce central dependency and preserve portable resolution.

### Source
- REM-08-398
- `design-notes/08-discovery-and-resolution-model.md`, Section 69

### Related Invariants
- CI-05
- CI-08
- AI-02

---

## REL-RES-180

### Title
Bulk-Resolution Operations

**Level:** Interoperability  
**Normative Keyword:** **MAY**

### Statement

A bulk-resolution interface **MAY** support multiple Relay Identifiers, document-version checks, changed-since queries, batched key updates or migration detection.

### Rationale

Bulk operations can serve indexers and large applications without defining a mandatory API shape.

### Source
- REM-08-400
- `design-notes/08-discovery-and-resolution-model.md`, Section 70

### Related Invariants
- CI-08
- CI-12
- AI-01

---

## REL-RES-181

### Title
Bulk Verification Equivalence

**Level:** Security  
**Normative Keyword:** **MUST**

### Statement

Bulk-resolution interfaces **MUST** preserve the same verification guarantees as individual resolution.

### Rationale

Batching cannot weaken the authority or integrity checks applied to any identity.

### Source
- REM-08-401
- `design-notes/08-discovery-and-resolution-model.md`, Section 70

### Related Invariants
- CI-03
- CI-08
- AI-06

---

# 4. Non-Normative Material Accounting

`REM-08-392`, `394` and `399` remain illustrative resolver-signature uses, transparency fields and bulk-resolution deployment context. No resolver implementation, signature-use policy, transparency schema, rate-limit value or bulk API shape is selected.

---

# 5. Consolidation and Traceability Record

All normative identifiers in `REM-08-374`–`401` appear in Source fields. The nine resolver threats and six publication items are consolidated into complete enumerations; all other normative sources remain independently traceable.

---

# 6. Editorial QA

- Coverage: Sections 66–70; `REM-08-374`–`401`.
- Numbering: `REL-RES-170`–`181`, continuous after `REL-RES-169`.
- All nine resolver threats remain represented.
- All six resolver publication items remain represented.
- Resolver provenance remains distinct from enclosed identity-evidence verification.
- The “independent” resolver scope and “unnecessarily” privacy qualification remain explicit.
- Rate limiting remains optional but cannot impose expensive proprietary dependency.
- Bulk resolution preserves individual verification guarantees.
- All three non-normative entries remain outside the catalogue.

---

# Editorial Review Notes

This part combines operational resolver security with transparency and scaling controls while preserving privacy, portability and per-identity verification.

This part is ready for founder review and later catalogue assembly.
