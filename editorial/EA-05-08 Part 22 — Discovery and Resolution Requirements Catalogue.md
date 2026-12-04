# EA-05-08 — Discovery and Resolution Requirements Catalogue

## Part 22 — Resolver Registry, Interoperability and Resolution Invariants

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Discovery and Resolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines resolver-registry authority boundaries, self-resolution and Provider-neutral interoperability, required-equivalent resolution operations, and the model's resolution invariants.

The authoritative source remains `design-notes/08-discovery-and-resolution-model.md`.

---

# 2. Scope

This part covers Sections 81–85 and `REM-08-448` through `REM-08-490`. Section 86 and later compliance scenarios are deferred.

---

# 3. Requirements

---

## REL-RES-215

### Title
Lightweight Resolver Registry

**Level:** Ecosystem  
**Normative Keyword:** **MAY**

### Statement

Relay **MAY** define a lightweight registry of resolver Services.

### Rationale

A directory can support resolver discovery without becoming identity authority.

### Source
- REM-08-448
- `design-notes/08-discovery-and-resolution-model.md`, Section 81

### Related Invariants
- CI-03
- CI-12
- AI-01

---

## REL-RES-216

### Title
Resolver Registry Fields

**Level:** Interoperability  
**Normative Keyword:** **MAY**

### Statement

A resolver registry **MAY** list a resolver endpoint, operator, supported protocol versions, public keys, jurisdiction, status and policy.

### Rationale

Optional operational metadata can support selection and verification without fixing a schema.

### Source
- REM-08-449
- `design-notes/08-discovery-and-resolution-model.md`, Section 81

### Related Invariants
- CI-08
- CI-12
- AI-01

---

## REL-RES-217

### Title
Registry Does Not Assign Identities

**Level:** Constitutional  
**Normative Keyword:** **SHOULD NOT**

### Statement

A resolver registry **SHOULD NOT** assign Relay Identities.

### Rationale

Directory operation must remain separate from identity creation authority.

### Source
- REM-08-450
- `design-notes/08-discovery-and-resolution-model.md`, Section 81

### Related Invariants
- CI-01
- CI-03
- AI-01

---

## REL-RES-218

### Title
Registry Does Not Decide Document Validity

**Level:** Constitutional  
**Normative Keyword:** **SHOULD NOT**

### Statement

A resolver registry **SHOULD NOT** decide which Identity Document is valid.

### Rationale

Document validity derives from identity authority and verification, not directory listing.

### Source
- REM-08-451
- `design-notes/08-discovery-and-resolution-model.md`, Section 81

### Related Invariants
- CI-03
- CI-08
- AI-06

---

## REL-RES-219

### Title
Registry Directory and Ownership Boundary

**Level:** Constitutional  
**Normative Keyword:** **MUST / MUST NOT**

### Statement

A resolver registry **MUST** operate as a directory of resolver Services and **MUST NOT** operate as a central identity owner.

### Rationale

The registry may aid discovery but cannot centralise identity ownership.

### Source
- REM-08-452
- `design-notes/08-discovery-and-resolution-model.md`, Section 81

### Related Invariants
- CI-01
- CI-03
- AI-01

---

## REL-RES-220

### Title
Self-Published and Self-Resolved Identity Document

**Level:** Architectural  
**Normative Keyword:** **MAY**

### Statement

A technically capable Relay Identity **MAY** publish and resolve its own Identity Document.

### Rationale

Self-resolution supports hosting independence.

### Source
- REM-08-453
- `design-notes/08-discovery-and-resolution-model.md`, Section 82

### Related Invariants
- CI-05
- CI-12
- AI-02

---

## REL-RES-221

### Title
Self-Hosting Protocol Equivalence

**Level:** Interoperability  
**Normative Keyword:** **MUST**

### Statement

Self-hosting **MUST** use the same Relay protocol rules as managed hosting.

### Rationale

Hosting choice cannot create a weaker or incompatible protocol profile.

### Source
- REM-08-454
- `design-notes/08-discovery-and-resolution-model.md`, Section 82

### Related Invariants
- CI-12
- AI-07

---

## REL-RES-222

### Title
Self-Hosted Commercial Independence

**Level:** Portability  
**Normative Keyword:** **SHOULD**

### Statement

A self-hosted Relay Identity **SHOULD** remain resolvable through compatible resolvers without approval from a commercial Provider.

### Rationale

Compatible resolution should not depend on commercial permission.

### Source
- REM-08-455
- `design-notes/08-discovery-and-resolution-model.md`, Section 82

### Related Invariants
- CI-05
- CI-12
- AI-02

---

## REL-RES-223

### Title
Compatible Provider Resolution

**Level:** Interoperability  
**Normative Keyword:** **SHOULD**

### Statement

A compliant resolver **SHOULD** be able to resolve Relay Identities hosted by any compatible Relay Provider.

### Rationale

Provider neutrality is required for ecosystem interoperability.

### Source
- REM-08-456
- `design-notes/08-discovery-and-resolution-model.md`, Section 83

### Related Invariants
- CI-05
- CI-12
- AI-07

---

## REL-RES-224

### Title
No Provider-Application Resolution Restriction

**Level:** Constitutional  
**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** restrict usable resolution results to its own applications.

### Rationale

Resolution cannot become a vertically integrated proprietary privilege.

### Source
- REM-08-457
- `design-notes/08-discovery-and-resolution-model.md`, Section 83

### Related Invariants
- CI-05
- CI-12
- AI-02

---

## REL-RES-225

### Title
Open Documented Resolution Formats

**Level:** Interoperability  
**Normative Keyword:** **SHOULD**

### Statement

Resolution output **SHOULD** use open, documented formats.

### Rationale

Documented formats enable independent compatible implementations.

### Source
- REM-08-458
- `design-notes/08-discovery-and-resolution-model.md`, Section 83

### Related Invariants
- CI-12
- AI-07

---

## REL-RES-226

### Title
Required-Equivalent Resolution Operations

**Level:** Interoperability  
**Normative Keyword:** **SHOULD**

### Statement

A compliant implementation **SHOULD** support operations equivalent to:

1. resolving a Relay Identifier;
2. resolving a Handle;
3. verifying a Handle binding;
4. reading the current Identity Document;
5. reading a specified Identity Document version;
6. verifying an Identity Document chain;
7. reading Service Descriptors;
8. reading protocol capabilities;
9. reporting migration status;
10. reporting identity status;
11. refreshing cached resolution;
12. detecting a stale Identity Document;
13. detecting an Identity Document fork;
14. reporting a resolution conflict;
15. resolving a Record URI to the Relay Identity's current Repository; and
16. retrieving a signed migration notice.

### Rationale

Behavioural coverage is required while the exact endpoint design remains deferred.

### Source
- REM-08-459
- REM-08-460
- REM-08-461
- REM-08-462
- REM-08-463
- REM-08-464
- REM-08-465
- REM-08-466
- REM-08-467
- REM-08-468
- REM-08-469
- REM-08-470
- REM-08-471
- REM-08-472
- REM-08-473
- REM-08-474
- `design-notes/08-discovery-and-resolution-model.md`, Section 84

### Related Invariants
- CI-08
- CI-12
- AI-07

---

## REL-RES-227

### Title
Handle Resolution Without Identifier Replacement

**Level:** Constitutional  
**Normative Keyword:** **MUST / MUST NOT**

### Statement

A Handle **MUST** resolve to a Relay Identifier and **MUST NOT** replace the Relay Identifier.

### Rationale

Handles are mutable resolution aids; the Relay Identifier remains the durable identity.

### Source
- REM-08-476
- `design-notes/08-discovery-and-resolution-model.md`, Section 85, Invariant 1

### Related Invariants
- CI-01
- CI-02
- AI-01

---

## REL-RES-228

### Title
Handle Change Preserves Identifier

**Level:** Constitutional  
**Normative Keyword:** **MUST NOT**

### Statement

Changing a Handle **MUST NOT** change the Relay Identifier.

### Rationale

Handle mutability cannot break identifier continuity.

### Source
- REM-08-477
- `design-notes/08-discovery-and-resolution-model.md`, Section 85, Invariant 2

### Related Invariants
- CI-01
- CI-02
- AI-01

---

## REL-RES-229

### Title
Provider Change Preserves Identifier

**Level:** Constitutional  
**Normative Keyword:** **MUST NOT**

### Statement

Changing a Provider **MUST NOT** change the Relay Identifier.

### Rationale

Provider portability depends on identity continuity.

### Source
- REM-08-478
- `design-notes/08-discovery-and-resolution-model.md`, Section 85, Invariant 3

### Related Invariants
- CI-01
- CI-05
- AI-02

---

## REL-RES-230

### Title
Service URL Is Not Permanent Identity

**Level:** Constitutional  
**Normative Keyword:** **MUST NOT**

### Statement

A Service URL **MUST NOT** be treated as the permanent Relay Identity.

### Rationale

Service locations can change while protocol identity persists.

### Source
- REM-08-479
- `design-notes/08-discovery-and-resolution-model.md`, Section 85, Invariant 4

### Related Invariants
- CI-01
- CI-02
- AI-01

---

## REL-RES-231

### Title
Released Handle Does Not Transfer History

**Level:** Constitutional  
**Normative Keyword:** **MUST NOT**

### Statement

A released Handle **MUST NOT** transfer historical identity continuity to its next holder.

### Rationale

Handle reassignment cannot transfer the former identity's history.

### Source
- REM-08-480
- `design-notes/08-discovery-and-resolution-model.md`, Section 85, Invariant 5

### Related Invariants
- CI-01
- CI-02
- AI-01

---

## REL-RES-232

### Title
Independent Replacement-Document Authority

**Level:** Constitutional  
**Normative Keyword:** **MUST NOT**

### Statement

The current Provider **MUST NOT** be the only authority capable of publishing a replacement Identity Document.

### Rationale

Identity recovery and portability cannot depend exclusively on the current Provider.

### Source
- REM-08-481
- `design-notes/08-discovery-and-resolution-model.md`, Section 85, Invariant 6

### Related Invariants
- CI-03
- CI-05
- AI-02

---

## REL-RES-233

### Title
Independently Verifiable Resolver Response

**Level:** Security  
**Normative Keyword:** **MUST**

### Statement

A resolver response **MUST** be independently verifiable.

### Rationale

Resolver trust cannot replace evidence verification.

### Source
- REM-08-482
- `design-notes/08-discovery-and-resolution-model.md`, Section 85, Invariant 7

### Related Invariants
- CI-03
- CI-08
- AI-06

---

## REL-RES-234

### Title
Search Ranking Does Not Determine Authority

**Level:** Constitutional  
**Normative Keyword:** **MUST NOT**

### Statement

Search ranking **MUST NOT** determine identity authority.

### Rationale

Discovery prominence cannot create identity authority.

### Source
- REM-08-483
- `design-notes/08-discovery-and-resolution-model.md`, Section 85, Invariant 8

### Related Invariants
- CI-03
- CI-08
- AI-01

---

## REL-RES-235

### Title
Read-Only Mirror Canonical-Writer Invariant

**Level:** Constitutional  
**Normative Keyword:** **MUST NOT**

### Statement

A read-only mirror **MUST NOT** be presented as the canonical write Provider.

### Rationale

Replica availability cannot confer write authority.

### Source
- REM-08-484
- `design-notes/08-discovery-and-resolution-model.md`, Section 85, Invariant 9

### Related Invariants
- CI-03
- CI-08
- AI-06

---

## REL-RES-236

### Title
Migration Redirect Authority Verification

**Level:** Security  
**Normative Keyword:** **MUST NOT**

### Statement

A migration redirect **MUST NOT** be followed without verifying identity authority.

### Rationale

Redirects cannot bypass migration authority checks.

### Source
- REM-08-485
- `design-notes/08-discovery-and-resolution-model.md`, Section 85, Invariant 10

### Related Invariants
- CI-03
- CI-05
- AI-02
- AI-06

---

## REL-RES-237

### Title
Detectable Current-Document Conflict

**Level:** Security  
**Normative Keyword:** **MUST**

### Statement

Conflicting current Identity Documents **MUST** produce a detectable resolution conflict.

### Rationale

Conflicts cannot be silently accepted as a single authoritative state.

### Source
- REM-08-486
- `design-notes/08-discovery-and-resolution-model.md`, Section 85, Invariant 11

### Related Invariants
- CI-08
- AI-06

---

## REL-RES-238

### Title
Repository Unavailability Does Not Negate Identity

**Level:** Constitutional  
**Normative Keyword:** **MUST NOT**

### Statement

Temporary Repository unavailability **MUST NOT** be treated as implying that the Relay Identity does not exist.

### Rationale

Operational availability remains distinct from identity existence.

### Source
- REM-08-487
- `design-notes/08-discovery-and-resolution-model.md`, Section 85, Invariant 12

### Related Invariants
- CI-01
- CI-03
- AI-01

---

## REL-RES-239

### Title
Pseudonymous Relay Identity

**Level:** Constitutional  
**Normative Keyword:** **MAY**

### Statement

A valid Relay Identity **MAY** be pseudonymous.

### Rationale

Protocol identity validity does not depend on disclosure of real-world identity.

### Source
- REM-08-488
- `design-notes/08-discovery-and-resolution-model.md`, Section 85, Invariant 13

### Related Invariants
- CI-01
- CI-04
- AI-05

---

## REL-RES-240

### Title
Moderation and Blocking Are Not Resolution Failure

**Level:** Constitutional  
**Normative Keyword:** **MUST NOT**

### Statement

Moderation or blocking decisions **MUST NOT** be represented as cryptographic resolution failure.

### Rationale

Policy status and cryptographic resolution status remain distinct.

### Source
- REM-08-489
- `design-notes/08-discovery-and-resolution-model.md`, Section 85, Invariant 14

### Related Invariants
- CI-03
- CI-08
- AI-10

---

## REL-RES-241

### Title
Terminated Identifier Non-Reassignment Invariant

**Level:** Constitutional  
**Normative Keyword:** **MUST NEVER**

### Statement

A terminated Relay Identifier **MUST NEVER** be assigned to another identity.

### Rationale

The invariant restates the absolute non-reassignment rule for terminated identifiers.

### Source
- REM-08-490
- `design-notes/08-discovery-and-resolution-model.md`, Section 85, Invariant 15

### Related Invariants
- CI-01
- CI-02
- AI-01

---

# 4. Unresolved and Provisional Material Accounting

`REM-08-475` remains **Open Question / Deferred Design**: the exact endpoint design for the required-equivalent operations is not defined. No endpoint path, transport binding, request schema or response schema is invented.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-08-448`–`490` appears in Source fields, except the explicitly deferred `REM-08-475`, which remains recorded above. All sixteen equivalent operations are consolidated into one complete enumeration; all fifteen invariants remain individually catalogued.

---

# 6. Editorial QA

- Coverage: Sections 81–85; `REM-08-448`–`490`.
- Numbering: `REL-RES-215`–`241`, continuous after `REL-RES-214`.
- Registry directory functions remain separate from identity authority.
- Self-hosting uses the same protocol rules as managed hosting.
- Commercial-Provider independence remains qualified to compatible resolvers.
- All sixteen required-equivalent operations remain represented.
- Exact endpoint design remains explicitly deferred.
- All fifteen invariants retain their source force.
- No endpoint design is invented.

---

# Editorial Review Notes

This part completes the model's resolver interoperability surface while preserving directory, hosting and endpoint-design boundaries and every stated resolution invariant.

This part is ready for founder review and later catalogue assembly.
