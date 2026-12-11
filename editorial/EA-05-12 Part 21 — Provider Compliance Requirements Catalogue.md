# EA-05-12 — Provider Compliance Requirements Catalogue

## Part 21 — Provider Compliance Invariants

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Provider Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part consolidates provider compliance invariants from the verified Provider Compliance extraction.

The authoritative design source remains `design-notes/12-provider-compliance-model.md`.

---

# 2. Scope

This part covers Sections 101–105 and `REM-12-210–229`. The next source section is deferred.

---

# 3. Requirements

---

## REL-PRV-206

### Title

No Provider ownership from hosting

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Hosting a Relay Identity **MUST NOT** give the Provider ownership of that Identity.

### Rationale

This requirement preserves a permanent Provider compliance invariant governing replaceability, authority, canonicality, portability or verifiability.

### Source

- REM-12-210
- `design-notes/12-provider-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-207

### Title

Provider replacement with stable Relay Identifier

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A Controller **MUST** be able to replace the Provider without changing the Relay Identifier.

### Rationale

This requirement preserves a permanent Provider compliance invariant governing replaceability, authority, canonicality, portability or verifiability.

### Source

- REM-12-211
- `design-notes/12-provider-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-208

### Title

Migration preserves Repository Identifiers and Record URIs

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Migration **MUST NOT** change Repository Identifiers or Record URIs.

### Rationale

This requirement preserves a permanent Provider compliance invariant governing replaceability, authority, canonicality, portability or verifiability.

### Source

- REM-12-212
- `design-notes/12-provider-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-209

### Title

No default sole Provider root authority

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Provider **MUST NOT** become the sole root authority by default.

### Rationale

This requirement preserves a permanent Provider compliance invariant governing replaceability, authority, canonicality, portability or verifiability.

### Source

- REM-12-213
- `design-notes/12-provider-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-210

### Title

Authorised Commits only alter canonical Repository state

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Canonical Repository state **MUST** be altered only by authorised Commits.

### Rationale

This requirement preserves a permanent Provider compliance invariant governing replaceability, authority, canonicality, portability or verifiability.

### Source

- REM-12-214
- `design-notes/12-provider-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-211

### Title

Unknown valid Schema and extension survival

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Unknown valid Schemas and extensions **MUST** survive storage, export and migration.

### Rationale

This requirement preserves a permanent Provider compliance invariant governing replaceability, authority, canonicality, portability or verifiability.

### Source

- REM-12-215
- `design-notes/12-provider-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-212

### Title

Independently readable and verifiable standard export

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A standard Relay export **MUST** be independently readable and verifiable.

### Rationale

This requirement preserves a permanent Provider compliance invariant governing replaceability, authority, canonicality, portability or verifiability.

### Source

- REM-12-216
- `design-notes/12-provider-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-213

### Title

No export-only operational-migration claim

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An export alone **MUST NOT** be represented as completed operational migration.

### Rationale

This requirement preserves a permanent Provider compliance invariant governing replaceability, authority, canonicality, portability or verifiability.

### Source

- REM-12-217
- `design-notes/12-provider-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-214

### Title

Canonical writes stop after migration cutover

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A source Provider **MUST** stop canonical writes after migration cutover.

### Rationale

This requirement preserves a permanent Provider compliance invariant governing replaceability, authority, canonicality, portability or verifiability.

### Source

- REM-12-218
- `design-notes/12-provider-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-215

### Title

No portable Identity authority from Provider token

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Provider-specific token **MUST NOT** constitute portable Identity authority.

### Rationale

This requirement preserves a permanent Provider compliance invariant governing replaceability, authority, canonicality, portability or verifiability.

### Source

- REM-12-219
- `design-notes/12-provider-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-216

### Title

Application revocation preserves prior canonical Records

**Level:** Constitutional

**Normative Keyword:** **MUST NOT / MUST**

### Statement

Revoking an Application **MUST** stop future access and **MUST NOT** delete the Application’s previous canonical Records.

### Rationale

This requirement preserves a permanent Provider compliance invariant governing replaceability, authority, canonicality, portability or verifiability.

### Source

- REM-12-220
- `design-notes/12-provider-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-217

### Title

First-party Application and Provider-infrastructure distinction

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

First-party Applications **MUST** remain distinguishable from Provider infrastructure.

### Rationale

This requirement preserves a permanent Provider compliance invariant governing replaceability, authority, canonicality, portability or verifiability.

### Source

- REM-12-221
- `design-notes/12-provider-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-218

### Title

No unrelated optional use from private hosting access

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Private hosting access **MUST NOT** authorise unrelated indexing, advertising or model training.

### Rationale

This requirement preserves a permanent Provider compliance invariant governing replaceability, authority, canonicality, portability or verifiability.

### Source

- REM-12-222
- `design-notes/12-provider-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-219

### Title

No protocol-invalidity representation for Provider policy

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Provider policy decision **MUST NOT** be misrepresented as protocol invalidity.

### Rationale

This requirement preserves a permanent Provider compliance invariant governing replaceability, authority, canonicality, portability or verifiability.

### Source

- REM-12-223
- `design-notes/12-provider-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-220

### Title

Suspension does not automatically terminate Relay Identity

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Suspension of a hosting service **MUST NOT** automatically terminate the Relay Identity.

### Rationale

This requirement preserves a permanent Provider compliance invariant governing replaceability, authority, canonicality, portability or verifiability.

### Source

- REM-12-224
- `design-notes/12-provider-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-221

### Title

Independent verification of Repository and export claims

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Independent tools **MUST** be able to verify a Provider’s Repository and export claims.

### Rationale

This requirement preserves a permanent Provider compliance invariant governing replaceability, authority, canonicality, portability or verifiability.

### Source

- REM-12-225
- `design-notes/12-provider-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-222

### Title

No canonical Backup or Mirror without activation authority

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Backup or Mirror **MUST NOT** become canonical without valid activation authority.

### Rationale

This requirement preserves a permanent Provider compliance invariant governing replaceability, authority, canonicality, portability or verifiability.

### Source

- REM-12-226
- `design-notes/12-provider-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-223

### Title

Incomplete, lost or unsupported migration-data disclosure

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A Provider **MUST** disclose incomplete, lost or unsupported migration data.

### Rationale

This requirement preserves a permanent Provider compliance invariant governing replaceability, authority, canonicality, portability or verifiability.

### Source

- REM-12-227
- `design-notes/12-provider-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-224

### Title

No unusable lawful migration from Provider-only encryption

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Provider-only encryption **MUST NOT** make lawful migration unusable.

### Rationale

This requirement preserves a permanent Provider compliance invariant governing replaceability, authority, canonicality, portability or verifiability.

### Source

- REM-12-228
- `design-notes/12-provider-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

## REL-PRV-225

### Title

Exact compliance profile and validation level

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A Relay compliance claim **MUST** identify its exact profile and validation level.

### Rationale

This requirement preserves a permanent Provider compliance invariant governing replaceability, authority, canonicality, portability or verifiability.

### Source

- REM-12-229
- `design-notes/12-provider-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-02
- CI-03
- CI-08
- CI-12

---

# 4. Non-Normative Material Accounting

The Provider Alpha scenario remains non-normative. Download-only portability, Provider-owned Identity and proprietary-Record loss remain non-compliant examples rather than additional requirements.

No illustrative actor, Identifier, implementation, operation name or test fixture becomes normative.

---

# 5. Consolidation and Traceability Record

Every identifier in `REM-12-210–229` appears in a Source field. Source qualifications and complete lists remain represented without unsupported promotion.

---

# 6. Editorial QA

- Coverage: Sections 101–105; `REM-12-210–229`.
- Numbering: `REL-PRV-206–225`.
- Normative entries: 20.
- Normative keyword strength remains source-faithful.
- Non-normative scenarios and examples remain outside catalogue numbering.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 21 consolidates its source block without importing later sections or resolving open questions.

This part is ready for founder review and later canonical assembly.
