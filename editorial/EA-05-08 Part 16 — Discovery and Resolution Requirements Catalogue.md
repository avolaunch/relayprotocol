# EA-05-08 — Discovery and Resolution Requirements Catalogue

## Part 16 — Negative Caching, Privacy and Discovery Services

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Discovery and Resolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines negative-caching controls, privacy and pseudonymity boundaries for resolution, legal-identity credential separation, and Discovery Service search and verification requirements.

The authoritative source remains `design-notes/08-discovery-and-resolution-model.md`.

---

# 2. Scope

This part covers Sections 51–55 and `REM-08-320` through `REM-08-339`. Section 56 and later Discovery-result requirements are deferred.

---

# 3. Requirements

---

## REL-RES-129

### Title
Negative Caching of Resolution Failures

**Level:** Operational  
**Normative Keyword:** **MAY**

### Statement

Resolvers **MAY** cache resolution failures.

### Rationale

Negative caching can reduce repeated work while remaining subject to short-lifetime constraints.

### Source
- REM-08-320
- `design-notes/08-discovery-and-resolution-model.md`, Section 51

### Related Invariants
- CI-08
- AI-01

---

## REL-RES-130

### Title
Short Negative-Cache Lifetimes

**Level:** Security  
**Normative Keyword:** **MUST**

### Statement

Negative cache entries **MUST** use short lifetimes.

### Rationale

Short lifetimes limit persistence of obsolete failures after an identity, Handle or resolver condition changes.

### Source
- REM-08-322
- `design-notes/08-discovery-and-resolution-model.md`, Section 51

### Related Invariants
- CI-08
- CI-10
- AI-01

---

## REL-RES-131

### Title
Qualified Alternate-Resolver Retry

**Level:** Security  
**Normative Keyword:** **SHOULD**

### Statement

High-authority clients **SHOULD** retry a failed resolution through another resolver when appropriate.

### Rationale

An alternate resolver can reduce dependence on a single failure result without imposing an unconditional retry requirement.

### Source
- REM-08-323
- `design-notes/08-discovery-and-resolution-model.md`, Section 51

### Related Invariants
- CI-08
- AI-06

---

## REL-RES-132

### Title
Identity-Specific Resolution Privacy

**Level:** Architectural  
**Normative Keyword:** **MAY**

### Statement

A Relay Identity **MAY** have privacy requirements affecting resolution disclosure.

### Rationale

Resolution disclosure must accommodate identities whose public interoperability needs differ from their private Service information.

### Source
- REM-08-325
- `design-notes/08-discovery-and-resolution-model.md`, Section 52

### Related Invariants
- CI-04
- CI-09
- AI-05

---

## REL-RES-133

### Title
Relay v0.1 Public-Resolution Minimisation

**Level:** Privacy  
**Normative Keyword:** **SHOULD**

### Statement

Relay v0.1 public resolution **SHOULD** expose only information required for public interoperability.

### Rationale

Data minimisation reduces unnecessary privacy exposure while retaining resolvability.

### Source
- REM-08-327
- `design-notes/08-discovery-and-resolution-model.md`, Section 52

### Related Invariants
- CI-04
- CI-09
- AI-05

---

## REL-RES-134

### Title
No Legal-Name Resolution Requirement

**Level:** Constitutional  
**Normative Keyword:** **MUST NOT**

### Statement

A Relay Identity **MUST NOT** be required to reveal a legal name as a condition of Relay resolution.

### Rationale

Relay resolution supports pseudonymous identity and does not make legal-name disclosure a prerequisite.

### Source
- REM-08-328
- `design-notes/08-discovery-and-resolution-model.md`, Section 53

### Related Invariants
- CI-01
- CI-04
- AI-05

---

## REL-RES-135

### Title
Pseudonymous Continuity Proof Boundary

**Level:** Constitutional  
**Normative Keyword:** **MUST / MUST NOT**

### Statement

Resolution of a pseudonymous Relay Identity **MUST** establish continuity of that pseudonymous identity and **MUST NOT**, by itself, be treated as proof of the real-world identity behind it.

### Rationale

The requirement preserves useful cryptographic continuity without overstating what resolution proves.

### Source
- REM-08-330
- `design-notes/08-discovery-and-resolution-model.md`, Section 53

### Related Invariants
- CI-01
- CI-08
- AI-01

---

## REL-RES-136

### Title
Legal-Identity Credentials

**Level:** Architectural  
**Normative Keyword:** **MAY**

### Statement

A Relay Identity **MAY** hold credentials asserting legal identity.

### Rationale

Legal-identity assertions are permitted without making them intrinsic to resolution.

### Source
- REM-08-331
- `design-notes/08-discovery-and-resolution-model.md`, Section 54

### Related Invariants
- CI-01
- CI-04
- AI-05

---

## REL-RES-137

### Title
Legal-Credential Separation From Resolution

**Level:** Constitutional  
**Normative Keyword:** **MUST**

### Statement

Credentials asserting legal identity **MUST** remain separate from Relay resolution.

### Rationale

Separation prevents basic resolvability from becoming an implicit disclosure or verification channel for sensitive legal identity.

### Source
- REM-08-332
- `design-notes/08-discovery-and-resolution-model.md`, Section 54

### Related Invariants
- CI-04
- CI-09
- AI-05

---

## REL-RES-138

### Title
No Incidental Sensitive Legal-Identity Disclosure

**Level:** Privacy  
**Normative Keyword:** **SHOULD NOT**

### Statement

A resolver **SHOULD NOT** expose sensitive legal-identity information merely because an application can resolve the Relay Identifier.

### Rationale

Successful resolution alone does not authorise access to sensitive legal-identity data.

### Source
- REM-08-333
- `design-notes/08-discovery-and-resolution-model.md`, Section 54

### Related Invariants
- CI-04
- CI-09
- AI-05

---

## REL-RES-139

### Title
Appropriate Credential Access for Legal Verification

**Level:** Application  
**Normative Keyword:** **SHOULD**

### Statement

Applications requiring legal-identity verification **SHOULD** request access to the appropriate credential.

### Rationale

Credential access provides an explicit, scoped path for verification instead of overloading public resolution.

### Source
- REM-08-334
- `design-notes/08-discovery-and-resolution-model.md`, Section 54

### Related Invariants
- CI-04
- CI-09
- AI-05

---

## REL-RES-140

### Title
Discovery Service Search

**Level:** Interoperability  
**Normative Keyword:** **MAY**

### Statement

A Discovery Service **MAY** allow users to search by name, Handle, organisation, topic, credential or public-profile content.

### Rationale

The permitted fields support discovery without making any particular search schema mandatory.

### Source
- REM-08-335
- `design-notes/08-discovery-and-resolution-model.md`, Section 55

### Related Invariants
- CI-01
- AI-01

---

## REL-RES-141

### Title
Relay Identifier in Discovery Results

**Level:** Interoperability  
**Normative Keyword:** **SHOULD**

### Statement

Discovery Service search results **SHOULD** include the Relay Identifier.

### Rationale

Including the durable identifier enables subsequent authoritative resolution.

### Source
- REM-08-336
- `design-notes/08-discovery-and-resolution-model.md`, Section 55

### Related Invariants
- CI-01
- CI-02
- AI-01

---

## REL-RES-142

### Title
Discovery Result Ranking

**Level:** Service  
**Normative Keyword:** **MAY**

### Statement

A Discovery Service **MAY** rank search results.

### Rationale

Ranking is an optional discovery aid rather than an identity-authority function.

### Source
- REM-08-337
- `design-notes/08-discovery-and-resolution-model.md`, Section 55

### Related Invariants
- CI-01
- AI-01

---

## REL-RES-143

### Title
Ranking Is Not Identity Authority

**Level:** Constitutional  
**Normative Keyword:** **MUST NOT**

### Statement

Discovery Service ranking **MUST NOT** be treated as establishing identity authority.

### Rationale

Search prominence cannot replace authoritative resolution and verification.

### Source
- REM-08-338
- `design-notes/08-discovery-and-resolution-model.md`, Section 55

### Related Invariants
- CI-03
- CI-08
- AI-01

---

## REL-RES-144

### Title
Selected Discovery Result Verification

**Level:** Application  
**Normative Keyword:** **SHOULD**

### Statement

A user **SHOULD** be able to verify a selected Discovery Service result through Relay resolution.

### Rationale

Verification connects non-authoritative discovery to authoritative identity evidence.

### Source
- REM-08-339
- `design-notes/08-discovery-and-resolution-model.md`, Section 55

### Related Invariants
- CI-03
- CI-08
- AI-01

---

# 4. Non-Normative Material Accounting

`REM-08-321`, `324`, `326` and `329` remain illustrative Handle-failure caching, privacy exposures, privacy-preserving approaches and pseudonymous-identity properties. No cache duration, privacy mechanism, pseudonymous profile shape or Discovery Service search schema is selected.

---

# 5. Consolidation and Traceability Record

All normative identifiers in `REM-08-320`–`339` appear in Source fields. Pseudonymous continuity and its real-world proof limitation remain in one dual-keyword requirement; all other normative sources remain independently traceable.

---

# 6. Editorial QA

- Coverage: Sections 51–55; `REM-08-320`–`339`.
- Numbering: `REL-RES-129`–`144`, continuous after `REL-RES-128`.
- Negative caching remains optional; short lifetimes remain mandatory.
- Alternate-resolver retry retains both “high-authority” and “when appropriate”.
- Public disclosure remains minimised as a Relay v0.1 recommendation.
- Legal-name disclosure is not required; voluntary, authorised credential disclosure is not prohibited.
- Legal-identity credentials remain separate from resolution.
- Discovery ranking remains optional and non-authoritative.
- All four non-normative entries remain outside the catalogue.

---

# Editorial Review Notes

This part preserves resolution privacy and pseudonymity while connecting optional Discovery Services to durable, independently verifiable identity resolution.

This part is ready for founder review and later catalogue assembly.
