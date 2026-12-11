# EA-05-13 — Application and Client Compliance Requirements Catalogue

## Part 21 — Application Compliance Invariants and Scenario Accounting

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Client Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines the application-compliance invariants and their non-normative scenario accounting.

The authoritative design source remains `design-notes/13-application-and-client-compliance-model.md`.

---

# 2. Scope

This part covers Sections 101–105 and `REM-13-238–261`.

---

# 3. Requirements

---

## REL-CLI-221

### Title

No Application ownership of Relay Identity through access

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** own a Relay Identity merely because the user accesses the Identity through that Application.

### Rationale

This requirement preserves application-independent identity, canonical ownership, portability and continuity across conforming implementations.

### Source

- REM-13-238
- `design-notes/13-application-and-client-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-222

### Title

No Application ownership of canonical Records created under user authority

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** own canonical Records merely because it creates them under user authority.

### Rationale

This requirement preserves application-independent identity, canonical ownership, portability and continuity across conforming implementations.

### Source

- REM-13-239
- `design-notes/13-application-and-client-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-223

### Title

Stable Record URI across Application replacement

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A Record URI **MUST** remain stable across Application replacement.

### Rationale

This requirement preserves application-independent identity, canonical ownership, portability and continuity across conforming implementations.

### Source

- REM-13-240
- `design-notes/13-application-and-client-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-224

### Title

Interface ownership without digital-continuity ownership

**Level:** Constitutional

**Normative Keyword:** **MAY** / **MUST NOT**

### Statement

An Application **MAY** own its interface and software, but **MUST NOT** own the user's canonical digital continuity.

### Rationale

This requirement preserves application-independent identity, canonical ownership, portability and continuity across conforming implementations.

### Source

- REM-13-241
- `design-notes/13-application-and-client-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-225

### Title

No undisclosed superior hidden source of user-created truth

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application's hidden internal database **MUST NOT** become an undisclosed superior source of user-created truth.

### Rationale

This requirement preserves application-independent identity, canonical ownership, portability and continuity across conforming implementations.

### Source

- REM-13-242
- `design-notes/13-application-and-client-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-226

### Title

Non-portable state classification and disclosure

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Non-portable feature state **MUST** be classified and disclosed.

### Rationale

This requirement preserves application-independent identity, canonical ownership, portability and continuity across conforming implementations.

### Source

- REM-13-243
- `design-notes/13-application-and-client-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-227

### Title

No destruction of unknown valid Schemas and extensions

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Unknown valid Schemas and extensions **MUST NOT** be destroyed.

### Rationale

This requirement preserves application-independent identity, canonical ownership, portability and continuity across conforming implementations.

### Source

- REM-13-244
- `design-notes/13-application-and-client-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-228

### Title

Local draft not canonical before Repository acceptance

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A local draft **MUST NOT** be treated as canonical until the Repository accepts it.

### Rationale

This requirement preserves application-independent identity, canonical ownership, portability and continuity across conforming implementations.

### Source

- REM-13-245
- `design-notes/13-application-and-client-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-229

### Title

Revocation stops authority without deleting canonical Records

**Level:** Constitutional

**Normative Keyword:** **MUST** / **MUST NOT**

### Statement

Revoking an Application **MUST** stop its future authority but **MUST NOT** delete canonical Records previously created through it.

### Rationale

This requirement preserves application-independent identity, canonical ownership, portability and continuity across conforming implementations.

### Source

- REM-13-246
- `design-notes/13-application-and-client-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-230

### Title

No implied Permission across actions or purposes

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Permission for one action or purpose **MUST NOT** imply Permission for another.

### Rationale

This requirement preserves application-independent identity, canonical ownership, portability and continuity across conforming implementations.

### Source

- REM-13-247
- `design-notes/13-application-and-client-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-231

### Title

No model-training Permission from AI inference

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

AI inference Permission **MUST NOT** imply model-training Permission.

### Rationale

This requirement preserves application-independent identity, canonical ownership, portability and continuity across conforming implementations.

### Source

- REM-13-248
- `design-notes/13-application-and-client-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-232

### Title

Event-trigger write-authority invariant

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Receiving an Event **MUST NOT** grant write authority.

### Rationale

This requirement preserves application-independent identity, canonical ownership, portability and continuity across conforming implementations.

### Source

- REM-13-249
- `design-notes/13-application-and-client-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-233

### Title

Cached data does not become canonical

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Cached data **MUST NOT** become canonical merely by being cached.

### Rationale

This requirement preserves application-independent identity, canonical ownership, portability and continuity across conforming implementations.

### Source

- REM-13-250
- `design-notes/13-application-and-client-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-234

### Title

Application moderation does not alter Repository validity

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Application moderation **MUST NOT** alter Repository validity.

### Rationale

This requirement preserves application-independent identity, canonical ownership, portability and continuity across conforming implementations.

### Source

- REM-13-251
- `design-notes/13-application-and-client-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-235

### Title

Provider change does not require Application-owned identity

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Changing Relay Provider **MUST NOT** require creation of a new Application-owned identity.

### Rationale

This requirement preserves application-independent identity, canonical ownership, portability and continuity across conforming implementations.

### Source

- REM-13-252
- `design-notes/13-application-and-client-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-236

### Title

Derived data requires valid acceptance for canonicality

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Derived data **MUST NOT** become canonical without valid acceptance.

### Rationale

This requirement preserves application-independent identity, canonical ownership, portability and continuity across conforming implementations.

### Source

- REM-13-253
- `design-notes/13-application-and-client-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-237

### Title

Application URL does not replace Record URI

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application URL **MUST NOT** replace the canonical Record URI.

### Rationale

This requirement preserves application-independent identity, canonical ownership, portability and continuity across conforming implementations.

### Source

- REM-13-254
- `design-notes/13-application-and-client-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-238

### Title

Application disappearance does not destroy supported canonical Records

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Application disappearance **MUST NOT** destroy canonical supported Records.

### Rationale

This requirement preserves application-independent identity, canonical ownership, portability and continuity across conforming implementations.

### Source

- REM-13-255
- `design-notes/13-application-and-client-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-239

### Title

First-party and third-party ownership-rule parity

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

First-party and third-party Applications **MUST** be subject to the same fundamental ownership rules.

### Rationale

This requirement preserves application-independent identity, canonical ownership, portability and continuity across conforming implementations.

### Source

- REM-13-256
- `design-notes/13-application-and-client-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-04
- CI-06
- CI-12

---

## REL-CLI-240

### Title

Compliance-claim profile and limitation disclosure

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Application compliance claims **MUST** identify the supported profile and limitations.

### Rationale

This requirement preserves application-independent identity, canonical ownership, portability and continuity across conforming implementations.

### Source

- REM-13-257
- `design-notes/13-application-and-client-compliance-model.md`, Sections 101–105

### Related Invariants

- CI-04
- CI-06
- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-13-258`: Publishing Application scenario is non-normative remains non-normative.
- `REM-13-259`: Decorative Relay copy is a non-compliant example remains non-normative.
- `REM-13-260`: Unknown-field destruction is a non-compliant example remains non-normative.
- `REM-13-261`: Application-owned Relationship is a non-compliant example remains non-normative.

No illustrative material in this part creates an additional requirement.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-13-238–261` appears in a Source field. Any non-normative item remains explicitly accounted for and does not receive a `REL-CLI` identifier.

---

# 6. Editorial QA

- Coverage: Sections 101–105; `REM-13-238–261`.
- Numbering: `REL-CLI-221–240`, continuous after `REL-CLI-220`.
- Normative entries: 20; non-normative entries: 4.
- Modal strength, conditions, exceptions, qualifications and provisional markers are preserved verbatim in each Statement.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 21 preserves the source's normative and non-normative boundaries without resolving later open questions.

This part is ready for founder review and later canonical assembly.
