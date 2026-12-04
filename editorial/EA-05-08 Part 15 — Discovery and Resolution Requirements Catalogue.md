# EA-05-08 — Discovery and Resolution Requirements Catalogue

## Part 15 — Capabilities, Version Negotiation and Resolution Failures

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Discovery and Resolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines capability authority boundaries, protocol-version negotiation and downgrade protection, and distinguishes Service availability from identity-resolution failure.

The authoritative source remains `design-notes/08-discovery-and-resolution-model.md`.

---

# 2. Scope

This part covers Sections 46–50 and `REM-08-291` through `REM-08-319`. Section 51 and later negative-caching requirements are deferred.

---

# 3. Requirements

---

## REL-RES-116

### Title
Signed Capability Document

**Level:** Interoperability  
**Normative Keyword:** **MAY**

### Statement

A Service endpoint **MAY** publish a signed capability document.

### Rationale

Signed capability information can support negotiation while remaining subordinate to identity authority.

### Source
- REM-08-292
- `design-notes/08-discovery-and-resolution-model.md`, Section 46

### Related Invariants
- CI-08
- AI-01

---

## REL-RES-117

### Title
Capability Authority Boundary

**Level:** Constitutional  
**Normative Keyword:** **MUST NOT**

### Statement

A capability document or claim **MUST NOT** override authority assignments in the Identity Document.

### Rationale

Operational capability cannot confer identity or Service authority that the Identity Document does not grant.

### Source
- REM-08-293
- `design-notes/08-discovery-and-resolution-model.md`, Section 46

### Related Invariants
- CI-03
- CI-08
- AI-06

---

## REL-RES-118

### Title
Different Supported Protocol Versions

**Level:** Interoperability  
**Normative Keyword:** **MAY**

### Statement

An Application and Provider **MAY** support different Relay protocol versions.

### Rationale

Version negotiation must accommodate independently evolving implementations.

### Source
- REM-08-294
- `design-notes/08-discovery-and-resolution-model.md`, Section 47

### Related Invariants
- CI-12
- AI-07

---

## REL-RES-119

### Title
Supported Version Discovery

**Level:** Interoperability  
**Normative Keyword:** **SHOULD**

### Statement

Resolution **SHOULD** expose supported Relay protocol versions.

### Rationale

Version visibility allows clients and Providers to identify compatible semantics.

### Source
- REM-08-295
- `design-notes/08-discovery-and-resolution-model.md`, Section 47

### Related Invariants
- CI-12
- AI-07

---

## REL-RES-120

### Title
Mutually Supported Version Selection

**Level:** Interoperability  
**Normative Keyword:** **MUST**

### Statement

The client **MUST** select a Relay protocol version supported by both the client and Provider.

### Rationale

Selecting an unsupported version would make the interpretation unreliable or incompatible.

### Source
- REM-08-297
- `design-notes/08-discovery-and-resolution-model.md`, Section 47

### Related Invariants
- CI-12
- AI-07

---

## REL-RES-121

### Title
No Silent Incompatible Reinterpretation

**Level:** Security  
**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** silently reinterpret data using semantics incompatible with the selected Relay protocol version.

### Rationale

Silent semantic changes could corrupt interoperability or weaken security expectations.

### Source
- REM-08-298
- `design-notes/08-discovery-and-resolution-model.md`, Section 47

### Related Invariants
- CI-08
- CI-12
- AI-06
- AI-07

---

## REL-RES-122

### Title
Downgrade-Protection Metadata

**Level:** Security  
**Normative Keyword:** **SHOULD**

### Statement

For downgrade protection, the Identity Document or Service Descriptor **SHOULD** identify:

1. the minimum accepted protocol version;
2. deprecated versions;
3. the applicable transition period; and
4. the required security profile.

### Rationale

The metadata makes unsafe or obsolete negotiation outcomes detectable.

### Source
- REM-08-299
- REM-08-300
- REM-08-301
- REM-08-302
- `design-notes/08-discovery-and-resolution-model.md`, Section 48

### Related Invariants
- CI-08
- CI-12
- AI-06
- AI-07

---

## REL-RES-123

### Title
Unsafe Downgrade Rejection

**Level:** Security  
**Normative Keyword:** **SHOULD**

### Statement

Clients **SHOULD** reject unsafe Relay protocol downgrades.

### Rationale

An attacker must not be able to force weaker semantics or security through version negotiation.

### Source
- REM-08-303
- `design-notes/08-discovery-and-resolution-model.md`, Section 48

### Related Invariants
- CI-08
- AI-06

---

## REL-RES-124

### Title
Resolution With Unavailable Service

**Level:** Architectural  
**Normative Keyword:** **MAY**

### Statement

Resolution **MAY** succeed while a resolved Service is unavailable.

### Rationale

Identity validity and current Service availability are separate conditions.

### Source
- REM-08-304
- `design-notes/08-discovery-and-resolution-model.md`, Section 49

### Related Invariants
- CI-01
- CI-03
- AI-01

---

## REL-RES-125

### Title
Service Availability Condition Distinction

**Level:** Interoperability  
**Normative Keyword:** **SHOULD**

### Statement

A resolution result **SHOULD** distinguish successful identity resolution from Repository unavailability, authorisation-Service unavailability, Provider migration and Service suspension.

### Rationale

Applications need accurate status rather than treating all operational failures as identity failure.

### Source
- REM-08-305
- `design-notes/08-discovery-and-resolution-model.md`, Section 49

### Related Invariants
- CI-01
- CI-03
- AI-01

---

## REL-RES-126

### Title
Service Unavailability Does Not Negate Identity

**Level:** Constitutional  
**Normative Keyword:** **MUST NOT**

### Statement

A resolver or Application **MUST NOT** interpret Service unavailability as proof that the Relay Identity does not exist.

### Rationale

Temporary operational failure cannot erase permanent protocol identity.

### Source
- REM-08-307
- `design-notes/08-discovery-and-resolution-model.md`, Section 49

### Related Invariants
- CI-01
- CI-03
- AI-01

---

## REL-RES-127

### Title
Correct Availability Condition Display

**Level:** Application  
**Normative Keyword:** **SHOULD**

### Statement

Applications **SHOULD** display the correct resolved availability condition.

### Rationale

Accurate presentation prevents users from confusing Service failure, migration or suspension with identity absence.

### Source
- REM-08-308
- `design-notes/08-discovery-and-resolution-model.md`, Section 49

### Related Invariants
- CI-01
- AI-10

---

## REL-RES-128

### Title
Resolution Failure Classification

**Level:** Interoperability  
**Normative Keyword:** **SHOULD**

### Statement

A resolver **SHOULD** distinguish:

1. unknown identity;
2. invalid identifier;
3. Handle not found;
4. Handle disputed;
5. invalid document signature;
6. stale document;
7. resolution conflict;
8. Service unavailable;
9. identity deactivated;
10. identity terminated; and
11. resolution restricted.

Each class **SHOULD** preserve the condition defined by its verified REM source.

### Rationale

Distinct failure classes allow clients to respond appropriately without collapsing validation, availability, lifecycle, conflict and restriction states.

### Source
- REM-08-309
- REM-08-310
- REM-08-311
- REM-08-312
- REM-08-313
- REM-08-314
- REM-08-315
- REM-08-316
- REM-08-317
- REM-08-318
- REM-08-319
- `design-notes/08-discovery-and-resolution-model.md`, Section 50

### Related Invariants
- CI-01
- CI-08
- CI-10
- AI-01
- AI-10

---

# 4. Non-Normative Material Accounting

`REM-08-291`, `296` and `306` remain illustrative capability topics, version JSON and availability labels. No capability vocabulary, response schema or literal status vocabulary is standardised.

---

# 5. Consolidation and Traceability Record

All normative identifiers in `REM-08-291`–`319` appear in Source fields. Downgrade fields and failure classes are consolidated without dropping their source distinctions or qualifications.

---

# 6. Editorial QA

- Coverage: Sections 46–50; `REM-08-291`–`319`.
- Numbering: `REL-RES-116`–`128`, continuous after `REL-RES-115`.
- Capability claims cannot override Identity Document authority.
- Negotiated versions must be mutually supported and semantically compatible.
- Downgrade metadata and rejection remain recommendations.
- Service availability remains distinct from identity existence.
- All eleven failure classes remain represented.

---

# Editorial Review Notes

This part combines interoperable capability and version negotiation with accurate, non-destructive resolution failure semantics.

This part is ready for founder review and later catalogue assembly.
