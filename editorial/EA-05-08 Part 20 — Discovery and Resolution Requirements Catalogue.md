# EA-05-08 — Discovery and Resolution Requirements Catalogue

## Part 20 — Blocking, Moderation and Identity Lifecycle Resolution

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Discovery and Resolution  
**Status:** Founder Review Draft

---

# 1. Purpose

This part separates resolution from blocking and moderation, distinguishes identity validity from Repository suspension, and defines deactivation and termination resolution semantics.

The authoritative source remains `design-notes/08-discovery-and-resolution-model.md`.

---

# 2. Scope

This part covers Sections 71–75 and `REM-08-402` through `REM-08-419`. Section 76 and later migration-status requirements are deferred.

---

# 3. Requirements

---

## REL-RES-182

### Title
Resolution of a Blocked Identity

**Level:** Application  
**Normative Keyword:** **MAY**

### Statement

An application **MAY** resolve a Relay Identity even when the user has blocked that identity.

### Rationale

Blocking governs interaction and presentation rather than identity existence.

### Source
- REM-08-402
- `design-notes/08-discovery-and-resolution-model.md`, Section 71

### Related Invariants
- CI-01
- AI-10

---

## REL-RES-183

### Title
Resolution and Interaction-Permission Separation

**Level:** Constitutional  
**Normative Keyword:** **MUST**

### Statement

Applications **MUST** treat Relay Identity resolution as distinct from interaction permission.

### Rationale

A valid identity can remain resolvable even when interaction is disallowed.

### Source
- REM-08-403
- `design-notes/08-discovery-and-resolution-model.md`, Section 71

### Related Invariants
- CI-01
- CI-03
- AI-10

---

## REL-RES-184

### Title
User-Block Effects

**Level:** Application  
**Normative Keyword:** **MAY**

### Statement

A user block **MAY** prevent identity display, event delivery, messages, relationship requests or Repository access.

### Rationale

Applications may enforce interaction controls without changing protocol identity.

### Source
- REM-08-404
- `design-notes/08-discovery-and-resolution-model.md`, Section 71

### Related Invariants
- CI-01
- CI-09
- AI-10

---

## REL-RES-185

### Title
Block Does Not Erase Identifier

**Level:** Constitutional  
**Normative Keyword:** **MUST NOT**

### Statement

A user block **MUST NOT** be treated as erasing the target Relay Identifier from existence.

### Rationale

Local interaction policy cannot destroy a permanent protocol identifier.

### Source
- REM-08-405
- `design-notes/08-discovery-and-resolution-model.md`, Section 71

### Related Invariants
- CI-01
- CI-02
- AI-01

---

## REL-RES-186

### Title
Application Moderation Refusal

**Level:** Application  
**Normative Keyword:** **MAY**

### Statement

An application **MAY** refuse to display or interact with a resolved Relay Identity under the application's moderation policy.

### Rationale

Application policy may control presentation and interaction after valid resolution.

### Source
- REM-08-406
- `design-notes/08-discovery-and-resolution-model.md`, Section 72

### Related Invariants
- CI-01
- AI-10

---

## REL-RES-187

### Title
Moderation and Cryptographic-Failure Distinction

**Level:** Application  
**Normative Keyword:** **SHOULD**

### Statement

An application **SHOULD** distinguish a valid Relay Identity blocked by application policy from an identity that could not be cryptographically resolved.

### Rationale

Users and systems need accurate policy and verification states.

### Source
- REM-08-407
- `design-notes/08-discovery-and-resolution-model.md`, Section 72

### Related Invariants
- CI-03
- CI-08
- AI-10

---

## REL-RES-188

### Title
Moderation Status Is Not Resolution Status

**Level:** Constitutional  
**Normative Keyword:** **MUST NOT**

### Statement

An application **MUST NOT** treat moderation status as resolution status.

### Rationale

Policy decisions cannot redefine the outcome of cryptographic identity resolution.

### Source
- REM-08-409
- `design-notes/08-discovery-and-resolution-model.md`, Section 72

### Related Invariants
- CI-03
- CI-08
- AI-10

---

## REL-RES-189

### Title
Repository Suspension With Valid Identity

**Level:** Architectural  
**Normative Keyword:** **MAY**

### Statement

A Provider **MAY** suspend a Repository while the Relay Identity remains valid.

### Rationale

Repository availability and identity validity are separate state dimensions.

### Source
- REM-08-410
- `design-notes/08-discovery-and-resolution-model.md`, Section 73

### Related Invariants
- CI-01
- CI-03
- AI-01

---

## REL-RES-190

### Title
Distinct Identity and Repository Suspension States

**Level:** Interoperability  
**Normative Keyword:** **MAY**

### Statement

Resolution **MAY** return distinct identity and Repository suspension states.

### Rationale

Separate states prevent operational suspension from being mistaken for identity invalidity.

### Source
- REM-08-411
- `design-notes/08-discovery-and-resolution-model.md`, Section 73

### Related Invariants
- CI-01
- CI-03
- AI-01

---

## REL-RES-191

### Title
Qualified Migration After Suspension

**Level:** Portability  
**Normative Keyword:** **MAY**

### Statement

Where permitted, the controller **MAY** migrate a suspended Repository to another Provider.

### Rationale

The qualified permission preserves migration as a possible remedy without overriding applicable constraints.

### Source
- REM-08-413
- `design-notes/08-discovery-and-resolution-model.md`, Section 73

### Related Invariants
- CI-05
- AI-02

---

## REL-RES-192

### Title
Final Deactivated Identity State

**Level:** Architectural  
**Normative Keyword:** **MAY**

### Statement

A deactivated Relay Identity **MAY** publish a final Identity Document state.

### Rationale

A final state can preserve authoritative lifecycle information after deactivation.

### Source
- REM-08-414
- `design-notes/08-discovery-and-resolution-model.md`, Section 74

### Related Invariants
- CI-01
- CI-08
- AI-01

---

## REL-RES-193

### Title
Deactivation-State Indicators

**Level:** Interoperability  
**Normative Keyword:** **MAY**

### Statement

A final deactivation state **MAY** indicate no active Repository Service, a read-only archival Service, no new application authorisations or optional reactivation authority.

### Rationale

Optional indicators can describe the remaining Services and authority after deactivation.

### Source
- REM-08-415
- `design-notes/08-discovery-and-resolution-model.md`, Section 74

### Related Invariants
- CI-01
- CI-03
- AI-01

---

## REL-RES-194

### Title
Historical References After Deactivation

**Level:** Constitutional  
**Normative Keyword:** **MUST**

### Statement

After identity deactivation, external references to the Relay Identifier **MUST** remain valid as historical references.

### Rationale

Deactivation cannot break durable references to the permanent identifier.

### Source
- REM-08-416
- `design-notes/08-discovery-and-resolution-model.md`, Section 74

### Related Invariants
- CI-01
- CI-02
- AI-01

---

## REL-RES-195

### Title
Signed Terminal Resolution Status

**Level:** Interoperability  
**Normative Keyword:** **SHOULD**

### Statement

A terminated Relay Identity **SHOULD** resolve to a signed terminal status.

### Rationale

A signed terminal state provides verifiable final lifecycle information.

### Source
- REM-08-417
- `design-notes/08-discovery-and-resolution-model.md`, Section 75

### Related Invariants
- CI-01
- CI-08
- AI-01

---

## REL-RES-196

### Title
Terminated Identifier Never Reassigned

**Level:** Constitutional  
**Normative Keyword:** **MUST NEVER**

### Statement

A terminated Relay Identifier **MUST NEVER** be reassigned.

### Rationale

Absolute non-reassignment preserves identity permanence and historical reference integrity.

### Source
- REM-08-419
- `design-notes/08-discovery-and-resolution-model.md`, Section 75

### Related Invariants
- CI-01
- CI-02
- AI-01

---

# 4. Non-Normative Material Accounting

`REM-08-408`, `412` and `418` remain illustrative moderation text, suspension-state JSON and terminal-status JSON. No block-policy effects, status vocabulary or lifecycle-result schema is standardised.

---

# 5. Consolidation and Traceability Record

All normative identifiers in `REM-08-402`–`419` appear in Source fields. Blocking, moderation, Repository suspension, deactivation and termination remain independently traceable.

---

# 6. Editorial QA

- Coverage: Sections 71–75; `REM-08-402`–`419`.
- Numbering: `REL-RES-182`–`196`, continuous after `REL-RES-181`.
- Blocking and moderation remain distinct from resolution and identifier existence.
- Identity validity remains separate from Repository and moderation status.
- “Where permitted” remains explicit on migration after suspension.
- Deactivation preserves historical reference validity.
- Terminal status remains recommended.
- Identifier reassignment after termination remains absolutely prohibited.
- All three non-normative entries remain outside the catalogue.

---

# Editorial Review Notes

This part preserves accurate identity resolution across local policy, Provider suspension and terminal lifecycle states without weakening identifier permanence.

This part is ready for founder review and later catalogue assembly.
