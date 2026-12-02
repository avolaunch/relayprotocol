# EA-05-06 — Migration and Portability Requirements Catalogue

## Part 12 — Activation and Resolution Cutover

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Migration and Portability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines activation authority, activation preconditions, Identity Document cutover and post-activation resolution behaviour.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`.

---

# 2. Scope

This part covers source Sections 31–33 and verified REM-06 entries `REM-06-225` through `REM-06-241`.

The illustrative updated Identity Document remains non-normative and does not establish final field names or a complete schema.

---

# 3. Requirements

---

## REL-MIG-201

### Title

Activation Establishes Destination Operational Authority

**Level:** Authority

**Normative Keyword:** **MUST**

### Statement

An implementation **MUST** treat activation as the high-authority step that makes the Destination Provider operationally authoritative.

### Rationale

A distinct high-authority step establishes an auditable boundary between source and destination operational authority.

### Source

- REM-06-225
- `design-notes/06-migration-and-portability-model.md`, Section 31

### Related Invariants

- CI-07
- AI-01
- AI-04

---

## REL-MIG-202

### Title

Verified Import Before Activation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Activation **SHOULD** require a verified import.

### Rationale

Verifying the imported state before cutover reduces the risk that operational authority moves to incomplete or corrupted state.

### Source

- REM-06-226
- `design-notes/06-migration-and-portability-model.md`, Section 31

### Related Invariants

- CI-03
- CI-07
- AI-04

---

## REL-MIG-203

### Title

Final Repository Head Agreement Before Activation

**Level:** Authority

**Normative Keyword:** **SHOULD**

### Statement

Activation **SHOULD** require agreement on the final Repository Head.

### Rationale

Agreement on the final head fixes the canonical history boundary transferred at activation.

### Source

- REM-06-227
- `design-notes/06-migration-and-portability-model.md`, Section 31

### Related Invariants

- CI-07
- AI-01
- AI-04

---

## REL-MIG-204

### Title

Destination Readiness Before Activation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Activation **SHOULD** require confirmed Destination Provider readiness.

### Rationale

Confirmed readiness reduces the risk of making an unavailable destination operationally authoritative.

### Source

- REM-06-228
- `design-notes/06-migration-and-portability-model.md`, Section 31

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-205

### Title

Controller Approval Before Activation

**Level:** Authority

**Normative Keyword:** **SHOULD**

### Statement

Activation **SHOULD** require Controller approval.

### Rationale

Controller approval binds the operational authority change to the identity's governing authority.

### Source

- REM-06-229
- `design-notes/06-migration-and-portability-model.md`, Section 31

### Related Invariants

- CI-01
- AI-01
- AI-04

---

## REL-MIG-206

### Title

Updated Identity Document Before Activation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Activation **SHOULD** require an updated Identity Document.

### Rationale

Preparing the authoritative discovery document before activation supports immediate resolution to destination services.

### Source

- REM-06-230
- `design-notes/06-migration-and-portability-model.md`, Section 31

### Related Invariants

- CI-01
- CI-03
- AI-04

---

## REL-MIG-207

### Title

Updated Service Locations Before Activation

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Activation **SHOULD** require updated service locations.

### Rationale

Current service locations allow relying parties to route operations to the newly authoritative destination.

### Source

- REM-06-231
- `design-notes/06-migration-and-portability-model.md`, Section 31

### Related Invariants

- CI-01
- CI-03
- CI-12

---

## REL-MIG-208

### Title

Destination Acknowledgement Before Activation

**Level:** Authority

**Normative Keyword:** **SHOULD**

### Statement

Activation **SHOULD** require Destination Provider acknowledgement.

### Rationale

Destination acknowledgement provides evidence that the destination accepts the authority and service obligations created by activation.

### Source

- REM-06-232
- `design-notes/06-migration-and-portability-model.md`, Section 31

### Related Invariants

- CI-03
- AI-01
- AI-04

---

## REL-MIG-209

### Title

Signed Activation Event

**Level:** Authority

**Normative Keyword:** **SHOULD**

### Statement

The activation event **SHOULD** be signed.

### Rationale

A signature makes the high-authority cutover attributable and verifiable.

### Source

- REM-06-233
- `design-notes/06-migration-and-portability-model.md`, Section 31

### Related Invariants

- CI-07
- AI-01
- AI-04

---

## REL-MIG-210

### Title

Historically Traceable Activation Event

**Level:** Authority

**Normative Keyword:** **SHOULD**

### Statement

The activation event **SHOULD** be historically traceable.

### Rationale

Historical traceability preserves evidence of when and how destination authority became effective.

### Source

- REM-06-234
- `design-notes/06-migration-and-portability-model.md`, Section 31

### Related Invariants

- CI-07
- AI-01
- AI-04

---

## REL-MIG-211

### Title

Identity Document Points To Destination

**Level:** Authority

**Normative Keyword:** **MUST**

### Statement

The Identity Document **MUST** be updated to point to the Destination Provider.

### Rationale

Authoritative identity resolution must route clients to the provider that holds operational authority after activation.

### Source

- REM-06-235
- `design-notes/06-migration-and-portability-model.md`, Section 32

### Related Invariants

- CI-01
- CI-03
- AI-04

---

## REL-MIG-212

### Title

Relay Identifier Remains Unchanged

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

The Relay Identifier **MUST** remain unchanged during activation and Identity Document update.

### Rationale

Stable identity across provider movement is the foundation of provider-independent continuity.

### Source

- REM-06-237
- `design-notes/06-migration-and-portability-model.md`, Section 32

### Related Invariants

- CI-01
- CI-03
- AI-04

---

## REL-MIG-213

### Title

Resolution Returns Destination Service Locations

**Level:** Architectural

**Normative Keyword:** **MUST**

### Statement

After activation, identity resolution **MUST** return the Destination Provider's current service locations.

### Rationale

Post-activation resolution must reflect the active provider so applications can reach the authoritative services.

### Source

- REM-06-238
- `design-notes/06-migration-and-portability-model.md`, Section 33

### Related Invariants

- CI-01
- CI-03
- CI-12

---

## REL-MIG-214

### Title

Applications Rediscover Providers Through Identity Resolution

**Level:** Architectural

**Normative Keyword:** **SHOULD**

### Statement

Applications **SHOULD** discover the current provider through identity resolution rather than permanently storing the former repository URL.

### Rationale

Resolution-based discovery preserves provider portability and prevents a former location from becoming permanent application state.

### Source

- REM-06-239
- `design-notes/06-migration-and-portability-model.md`, Section 33

### Related Invariants

- CI-01
- CI-03
- CI-12

---

## REL-MIG-215

### Title

Temporary Caches May Retain Former Locations

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Temporary caches **MAY** continue to hold former service locations during migration transition.

### Rationale

The permission recognises bounded propagation delay without treating stale locations as authoritative.

### Source

- REM-06-240
- `design-notes/06-migration-and-portability-model.md`, Section 33

### Related Invariants

- CI-03
- CI-12
- AI-04

---

## REL-MIG-216

### Title

Transitional Redirection May Be Required

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Transitional redirection **MAY** be required while cached former service locations remain in use.

### Rationale

Temporary redirection can bridge cache propagation while authoritative discovery moves to destination locations.

### Source

- REM-06-241
- `design-notes/06-migration-and-portability-model.md`, Section 33

### Related Invariants

- CI-03
- CI-12
- AI-04

---

# 4. Non-Normative Accounting

## REM-06-236 — Updated Identity Document JSON

The illustrated updated Identity Document is a **non-normative example**. It may show destination repository, authorisation and event services, the previous document hash, a migration reference and a signature, but it establishes neither final field names nor a complete Identity Document schema and generates no catalogue identifier.

---

# 5. Editorial QA

### Coverage verification

- Covered REM range: `REM-06-225`–`REM-06-241`.
- All seventeen entries are represented or explicitly accounted for.
- Section 34 is excluded.

### Numbering verification

- Previous final identifier: `REL-MIG-200`.
- Current range: `REL-MIG-201`–`REL-MIG-216`.
- The sixteen identifiers are continuous and unique.

### Normative-strength verification

- Activation authority and mandatory Identity Document, identifier and resolution effects retain `MUST`.
- Activation prerequisites, evidence and application discovery retain `SHOULD`.
- Cache and redirection transition possibilities retain `MAY`.
- The Identity Document example remains explicitly non-normative.

### Traceability verification

Every normative requirement cites its verified REM-06 entry and source section. The illustrative object remains outside normative numbering.

---

# Editorial Review Notes

Part 12 establishes activation as the destination-authority boundary, preserves the Relay Identifier while service locations move, and makes identity resolution the basis for application rediscovery.

This part is ready for founder review and later canonical assembly.
