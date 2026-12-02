# EA-05-04 — Application and Permission Requirements Catalogue

## Part 15 — Open Issues, Provisional v0.1 Decisions and Core Application Principle

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Permission  
**Status:** Founder Review Draft — Catalogue Complete

---

# 1. Purpose

This part accounts for the unresolved Application and Permission design questions, catalogues the provisional v0.1 decisions without presenting them as final protocol decisions, and preserves the model's core application principle.

The authoritative design source remains `design-notes/04-application-and-permission-model.md`.

---

# 2. Scope

This part covers Sections 68–70 and `REM-04-793` through `REM-04-831`.

Section 68 contains twelve unresolved, non-normative open design issues. They are accounted for in this part but generate no `REL-APP` requirements.

Section 69 contains sixteen provisional v0.1 source bullets represented by twenty-three REM entries. Their catalogue requirements remain explicitly provisional.

Section 70 supplies three normative core-principle requirements. Its final Relationship Model hand-off is a non-normative boundary note and generates no Application and Permission requirement.

---

# 3. Requirements

---

## REL-APP-309

### Title

Stable Application Identity

**Level:** Provisional v0.1

**Normative Keyword:** **MUST**

### Statement

**PROVISIONAL v0.1.** Every Relay Application **MUST** have a stable Application Identity.

### Rationale

Stable protocol identity permits durable attribution, grant binding and application recognition independently of mutable presentation.

### Source

- REM-04-805
- `design-notes/04-application-and-permission-model.md`, Section 69

### Related Invariants

- CI-05

---

## REL-APP-310

### Title

Signed and Versioned Application Manifest

**Level:** Provisional v0.1

**Normative Keyword:** **MUST**

### Statement

**PROVISIONAL v0.1.** Every Relay Application **MUST** publish a signed Application Manifest, and every Application Manifest **MUST** be versioned.

### Rationale

Signing supports provenance while versioning distinguishes the application declarations to which approval and review apply.

### Source

- REM-04-806
- REM-04-807
- `design-notes/04-application-and-permission-model.md`, Section 69

### Related Invariants

- CI-05
- CI-10

---

## REL-APP-311

### Title

Explicit and Revocable Permission Grants

**Level:** Provisional v0.1

**Normative Keyword:** **MUST**

### Statement

**PROVISIONAL v0.1.** Permission Grants **MUST** be explicit and **MUST** be revocable.

### Rationale

Delegated authority must be positively expressed and capable of withdrawal.

### Source

- REM-04-808
- REM-04-809
- `design-notes/04-application-and-permission-model.md`, Section 69

### Related Invariants

- CI-06

---

## REL-APP-312

### Title

Resource-and-Action Permission Scopes

**Level:** Provisional v0.1

**Normative Keyword:** **MUST**

### Statement

**PROVISIONAL v0.1.** Permission scopes **MUST** be defined by resource and action.

### Rationale

Resource-and-action scoping prevents undifferentiated authority.

### Source

- REM-04-810
- `design-notes/04-application-and-permission-model.md`, Section 69

### Related Invariants

- CI-06

---

## REL-APP-313

### Title

Separate Use and Handling Declarations

**Level:** Provisional v0.1

**Normative Keyword:** **MUST**

### Statement

**PROVISIONAL v0.1.** Purpose, retention, onward sharing and AI use **MUST** each be declared separately.

### Rationale

These are independently significant dimensions of authority and data handling and cannot be collapsed into a general access declaration.

### Source

- REM-04-811
- REM-04-812
- REM-04-813
- REM-04-814
- `design-notes/04-application-and-permission-model.md`, Section 69

### Related Invariants

- CI-06
- CI-11

---

## REL-APP-314

### Title

Partial Permission Approval

**Level:** Provisional v0.1

**Normative Keyword:** **MUST**

### Statement

**PROVISIONAL v0.1.** The Permission Model **MUST** support partial approval of an application's requested authority.

### Rationale

A user must be able to approve an acceptable subset without accepting the complete request.

### Source

- REM-04-815
- `design-notes/04-application-and-permission-model.md`, Section 69

### Related Invariants

- CI-06

---

## REL-APP-315

### Title

Short-Lived Ordinary Access

**Level:** Provisional v0.1

**Normative Keyword:** **MUST**

### Statement

**PROVISIONAL v0.1.** Ordinary application access **MUST** use short-lived tokens.

### Rationale

Short-lived ordinary access limits the duration of exposed operational authority.

### Source

- REM-04-816
- `design-notes/04-application-and-permission-model.md`, Section 69

### Related Invariants

- CI-06

---

## REL-APP-316

### Title

Renewable Long-Running Authority

**Level:** Provisional v0.1

**Normative Keyword:** **MUST**

### Statement

**PROVISIONAL v0.1.** Long-running application access **MUST** use renewable authority.

### Rationale

Long-running access must remain subject to an authority lifecycle rather than becoming permanent merely through continued operation.

### Source

- REM-04-817
- `design-notes/04-application-and-permission-model.md`, Section 69

### Related Invariants

- CI-06

---

## REL-APP-317

### Title

Separate Approval for High-Authority Operations

**Level:** Provisional v0.1

**Normative Keyword:** **MUST**

### Statement

**PROVISIONAL v0.1.** High-authority operations **MUST** require separate approval.

### Rationale

Elevated authority must not be implied by ordinary application approval.

### Source

- REM-04-818
- `design-notes/04-application-and-permission-model.md`, Section 69

### Related Invariants

- CI-06

---

## REL-APP-318

### Title

Canonical Record Continuity After Revocation

**Level:** Provisional v0.1

**Normative Keyword:** **MUST**

### Statement

**PROVISIONAL v0.1.** Canonical records created through an application **MUST** remain after application revocation unless they are separately and validly deleted.

### Rationale

Revocation ends application authority but does not itself erase valid repository state.

### Source

- REM-04-819
- `design-notes/04-application-and-permission-model.md`, Section 69

### Related Invariants

- CI-04
- AI-01

---

## REL-APP-319

### Title

Re-authorisation for Materially Expanded Behaviour

**Level:** Provisional v0.1

**Normative Keyword:** **MUST**

### Statement

**PROVISIONAL v0.1.** Materially expanded application behaviour **MUST** require re-authorisation before the expanded behaviour is exercised.

### Rationale

Existing approval cannot silently authorise a material expansion of application behaviour.

### Source

- REM-04-820
- `design-notes/04-application-and-permission-model.md`, Section 69

### Related Invariants

- CI-06
- CI-10

---

## REL-APP-320

### Title

Private Provider Authorisation Audit Records

**Level:** Provisional v0.1

**Normative Keyword:** **MUST**

### Statement

**PROVISIONAL v0.1.** Relay Providers **MUST** maintain private authorisation audit records.

### Rationale

Private audit records support accountability without making authorisation history public by default.

### Source

- REM-04-821
- `design-notes/04-application-and-permission-model.md`, Section 69

### Related Invariants

- CI-10
- CI-11

---

## REL-APP-321

### Title

Connected-Application Inspection and Revocation

**Level:** Provisional v0.1

**Normative Keyword:** **MUST**

### Statement

**PROVISIONAL v0.1.** Users **MUST** be able to inspect connected applications and **MUST** be able to revoke application access.

### Rationale

Continuing user control requires visibility of connected applications and the ability to withdraw their access.

### Source

- REM-04-822
- REM-04-823
- `design-notes/04-application-and-permission-model.md`, Section 69

### Related Invariants

- CI-02
- CI-06

---

## REL-APP-322

### Title

Safe Permission Grant Continuity During Migration

**Level:** Provisional v0.1

**Normative Keyword:** **SHOULD**

### Statement

**PROVISIONAL v0.1.** Provider migration **SHOULD** preserve Permission Grants where continuation is safe.

### Rationale

Safe grant continuity reduces unnecessary reconfiguration while retaining the qualification that unsafe authority must not be carried forward.

### Source

- REM-04-824
- `design-notes/04-application-and-permission-model.md`, Section 69

### Related Invariants

- CI-03
- CI-06

---

## REL-APP-323

### Title

Provider-Specific Token Replacement During Migration

**Level:** Provisional v0.1

**Normative Keyword:** **MUST**

### Statement

**PROVISIONAL v0.1.** Provider migration **MUST** replace provider-specific tokens rather than copying or continuing them unchanged.

### Rationale

Provider-specific credentials cannot remain valid merely by being transferred to a new provider context.

### Source

- REM-04-825
- `design-notes/04-application-and-permission-model.md`, Section 69

### Related Invariants

- CI-03
- CI-06

---

## REL-APP-324

### Title

OAuth-Compatible Authorisation Preference

**Level:** Provisional v0.1

**Normative Keyword:** **SHOULD**

### Statement

**PROVISIONAL v0.1.** Relay v0.1 **SHOULD** prefer OAuth-compatible authorisation practices over a wholly proprietary login mechanism.

### Rationale

Compatibility with established authorisation practices supports interoperability while preserving the source's preference-level strength.

### Source

- REM-04-826
- `design-notes/04-application-and-permission-model.md`, Section 69

### Related Invariants

None identified.

---

## REL-APP-325

### Title

Initially Contractual and Auditable Purpose Restrictions

**Level:** Provisional v0.1

**Normative Keyword:** **MAY**

### Statement

**PROVISIONAL v0.1.** Relay v0.1 **MAY** initially represent some purpose restrictions as contractual and auditable commitments rather than fully technically enforceable controls.

### Rationale

The provisional baseline permits staged technical enforcement while retaining explicit and auditable purpose commitments.

### Source

- REM-04-827
- `design-notes/04-application-and-permission-model.md`, Section 69

### Related Invariants

- CI-06
- CI-10

---

## REL-APP-326

### Title

Temporary Application Authority

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A Relay Application **MUST** receive only temporary authority to interact with a person's digital continuity.

### Rationale

Application authority is delegated for a bounded period or renewable lifecycle and does not become permanent merely because an application or installation persists.

### Source

- REM-04-828
- `design-notes/04-application-and-permission-model.md`, Section 70

### Related Invariants

- CI-06

---

## REL-APP-327

### Title

Limited Application Authority

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A Relay Application **MUST** receive only authority limited by its valid approval basis, resources, actions, purposes, duration and applicable conditions.

### Rationale

The Application and Permission Model delegates bounded authority rather than general control over the Relay Identity, Repository or digital continuity.

### Source

- REM-04-829
- `design-notes/04-application-and-permission-model.md`, Section 70

### Related Invariants

- CI-06

---

## REL-APP-328

### Title

No Application Ownership of Digital Continuity

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Relay Application **MUST NOT** receive or be represented as receiving ownership of the person's digital continuity.

### Rationale

Delegated application authority does not transfer ownership of the Relay Identity, Repository, records, relationships or other continuity objects.

### Source

- REM-04-830
- `design-notes/04-application-and-permission-model.md`, Section 70

### Related Invariants

- CI-02
- CI-04

---

# 4. Non-normative open-design accounting

The following Section 68 entries are retained for founder and design review but generate no settled catalogue requirement:

| REM identifier | Open design issue | Catalogue treatment |
|---|---|---|
| REM-04-793 | Authorisation standard | Excluded as unresolved and non-normative |
| REM-04-794 | Grant storage | Excluded as unresolved and non-normative |
| REM-04-795 | Purpose enforcement | Excluded as unresolved and non-normative |
| REM-04-796 | Field-level access | Excluded as unresolved and non-normative |
| REM-04-797 | Delegated keys | Excluded as unresolved and non-normative |
| REM-04-798 | Cross-provider grants | Excluded as unresolved and non-normative |
| REM-04-799 | Application trust registry | Excluded as unresolved and non-normative |
| REM-04-800 | Material manifest change | Excluded as unresolved and non-normative |
| REM-04-801 | AI vocabulary | Excluded as unresolved and non-normative |
| REM-04-802 | Legal terms | Excluded as unresolved and non-normative |
| REM-04-803 | Public data access | Excluded as unresolved and non-normative |
| REM-04-804 | Installation identity | Excluded as unresolved and non-normative |

No candidate answer is selected or implied.

---

# 5. Non-normative model-boundary accounting

`REM-04-831` identifies the Relationship Model as the next design model. It is an editorial transition, generates no `REL-APP` requirement and imports no Relationship Model obligation.

---

# 6. REM coverage and consolidation

All entries `REM-04-793` through `REM-04-831` are explicitly accounted for.

- `REM-04-793`–`REM-04-804` are excluded as unresolved, non-normative open design issues.
- `REM-04-805`–`REM-04-827` are represented by `REL-APP-309`–`REL-APP-325` with visible provisional status.
- `REM-04-828`–`REM-04-830` are represented by `REL-APP-326`–`REL-APP-328`.
- `REM-04-831` is excluded as a non-normative model-boundary note.

Compatible entries are consolidated only where their source strength and independently testable effects remain explicit. Migration grant continuity and provider-specific token replacement remain separate because they carry different normative keywords.

---

# 7. Editorial QA record

- Previous endpoint: `REL-APP-308`; this part runs `REL-APP-309`–`REL-APP-328`.
- Total requirements: 20; numbering is continuous.
- All twenty-three Section 69 REM entries remain explicitly labelled `PROVISIONAL v0.1`.
- Section 69 preserves fourteen `MUST`-level catalogue requirements, two `SHOULD`-level catalogue requirements and one `MAY`-level catalogue requirement.
- Safe migration continuity retains the qualification “where continuation is safe”.
- OAuth compatibility remains a preference, not an unconditional mandate.
- Contractual and auditable purpose restrictions remain permitted by `MAY`, not required.
- Section 70 preserves temporary authority, limited authority and non-ownership without selecting a token lifetime, renewal mechanism or implementation structure.
- The twelve Section 68 questions generate no normative catalogue requirements.
- The Relationship Model hand-off generates no Application and Permission requirement.
- No example field, vocabulary, physical schema or unresolved design answer is selected.

---

# 8. Catalogue closure

EA-05-04 Parts 1–15 collectively cover Sections 1–70 and `REM-04-001` through `REM-04-831`.

The catalogue sequence begins at `REL-APP-001` and concludes at `REL-APP-328`. Subject to end-to-end catalogue review, the Application and Permission Requirements Catalogue is complete.
