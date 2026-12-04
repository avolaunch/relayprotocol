# EA-05-09 — Schema and Interoperability Requirements Catalogue

## Part 11 — Credentials, Moderation, Inheritance and Schema Composition

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Schema and Interoperability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part supports established credential formats, keeps moderation assertions separate from target Records, limits inheritance and defines safe reusable composition and object-representation boundaries.

The authoritative design source remains `design-notes/09-schema-and-interoperability-model.md`.

---

# 2. Scope

This part covers Sections 51–55 and `REM-09-189–207`. Section 56 and later Record-granularity requirements are deferred.

---

# 3. Requirements

---

## REL-SCH-138

### Title

External Credential Reference

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

Relay **MAY** reference externally issued credentials.

### Rationale

External credential ecosystems can interoperate with Relay without being redefined as Relay-native formats.

### Source

- REM-09-189
- `design-notes/09-schema-and-interoperability-model.md`, Section 51

### Related Invariants

- CI-08
- CI-11

---

## REL-SCH-139

### Title

Credential Schema Semantic Distinctions

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A credential Schema **SHOULD** distinguish credential content, issuer, subject, holder, issuance, expiration, revocation and verification method.

### Rationale

The eight distinctions prevent credential content, roles and lifecycle status from being conflated.

### Source

- REM-09-190
- `design-notes/09-schema-and-interoperability-model.md`, Section 51

### Related Invariants

- CI-08
- CI-10

---

## REL-SCH-140

### Title

Established Credential Format Reuse

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

Relay **SHOULD** avoid inventing a separate incompatible credential system where an established credential format can be referenced safely.

### Rationale

Safe reuse avoids unnecessary incompatibility and competing credential semantics.

### Source

- REM-09-191
- `design-notes/09-schema-and-interoperability-model.md`, Section 51

### Related Invariants

- CI-08
- CI-12

---

## REL-SCH-141

### Title

Separate Moderation Label Records

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

Moderation labels **SHOULD** remain separate Relay Records.

### Rationale

Separate Records preserve provenance and prevent moderation state from rewriting the subject.

### Source

- REM-09-192
- `design-notes/09-schema-and-interoperability-model.md`, Section 52

### Related Invariants

- CI-10
- AI-07

---

## REL-SCH-142

### Title

Moderation Target Record Mutation Prohibition

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A moderation Record **MUST NOT** modify its target Record.

### Rationale

Moderation is an assertion about a target, not authority to mutate it.

### Source

- REM-09-194
- `design-notes/09-schema-and-interoperability-model.md`, Section 52

### Related Invariants

- CI-10
- AI-07

---

## REL-SCH-143

### Title

Application Moderation Trust Choice

**Level:** Application

**Normative Keyword:** **MAY**

### Statement

Applications **MAY** choose which moderation Schemas and issuers they trust.

### Rationale

Application trust policy remains distinct from protocol validity.

### Source

- REM-09-195
- `design-notes/09-schema-and-interoperability-model.md`, Section 52

### Related Invariants

- CI-11
- AI-07

---

## REL-SCH-144

### Title

Limited Schema Inheritance

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

Relay **MAY** support limited Schema inheritance.

### Rationale

The source permits inheritance only in a limited form.

### Source

- REM-09-196
- `design-notes/09-schema-and-interoperability-model.md`, Section 53

### Related Invariants

- CI-12
- AI-09

---

## REL-SCH-145

### Title

Compatible Inherited Field Addition

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

Schema inheritance **MAY** allow an Application to add fields while retaining compatibility with the base Schema type.

### Rationale

Compatible field addition may reuse a base type without changing its meaning.

### Source

- REM-09-198
- `design-notes/09-schema-and-interoperability-model.md`, Section 53

### Related Invariants

- CI-04
- CI-12
- AI-09

---

## REL-SCH-146

### Title

v0.1 Composition Preference

**Level:** Provisional

**Normative Keyword:** **MAY**

### Statement

Relay v0.1 **MAY** prefer Schema composition and extensions over unrestricted inheritance.

### Rationale

The explicit v0.1 permission preserves the source's cautious preference without banning inheritance.

### Source

- REM-09-200
- `design-notes/09-schema-and-interoperability-model.md`, Section 53

### Related Invariants

- CI-12
- AI-09

---

## REL-SCH-147

### Title

Reusable Schema Component Reference

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A Relay Record **MAY** reference reusable Schema components.

### Rationale

Component references permit reuse without copying every shared structure.

### Source

- REM-09-201
- `design-notes/09-schema-and-interoperability-model.md`, Section 54

### Related Invariants

- CI-09
- CI-12

---

## REL-SCH-148

### Title

Reusable Component Version and Integrity

**Level:** Verification

**Normative Keyword:** **MUST**

### Statement

Reusable Schema components **MUST** be versioned and integrity-addressed.

### Rationale

Versioning and integrity addressing make reused components historically identifiable and verifiable.

### Source

- REM-09-204
- `design-notes/09-schema-and-interoperability-model.md`, Section 54

### Related Invariants

- CI-08
- CI-10
- AI-09

---

## REL-SCH-149

### Title

Related Information Representation Declaration

**Level:** Interoperability

**Normative Keyword:** **SHOULD**

### Statement

A Relay Schema **SHOULD** define whether related information is embedded in the Record, referenced as another Record, represented as a Blob or represented as a Relationship.

### Rationale

The four representations must be distinguished so implementations know the intended object boundary.

### Source

- REM-09-205
- `design-notes/09-schema-and-interoperability-model.md`, Section 55

### Related Invariants

- CI-05
- CI-10

---

## REL-SCH-150

### Title

Unnecessary Shared Object Duplication Avoidance

**Level:** Interoperability

**Normative Keyword:** **SHOULD NOT**

### Statement

Shared objects **SHOULD NOT** be duplicated unnecessarily.

### Rationale

Avoiding needless duplication reduces inconsistent copies while retaining the source qualification.

### Source

- REM-09-207
- `design-notes/09-schema-and-interoperability-model.md`, Section 55

### Related Invariants

- CI-05
- CI-10

---

# 4. Non-Normative Material Accounting

- `REM-09-193`: moderation fields remain illustrative.
- `REM-09-197`: inheritance syntax remains illustrative.
- `REM-09-199`: inheritance complexity remains risk analysis.
- `REM-09-202`: reusable component categories remain illustrative.
- `REM-09-203`: component-reuse benefits remain rationale.
- `REM-09-206`: project embedding and references remain an example.

No credential format, moderation vocabulary, inheritance syntax, component vocabulary or composition pattern is standardised.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-09-189–207` appears in a Source field. Six example or rationale entries remain explicitly non-normative. The v0.1 composition preference retains its explicit MAY and limited scope.

---

# 6. Editorial QA

- Coverage: Sections 51–55; `REM-09-189–207`.
- Numbering: `REL-SCH-138–150`, continuous after `REL-SCH-137`.
- All eight credential distinctions remain explicit.
- Established credential formats retain the safe-reference qualification.
- Moderation labels remain separate and cannot modify targets.
- Application issuer trust remains a permission.
- Inheritance remains limited; composition preference remains a v0.1 permission.
- Reusable components remain versioned and integrity-addressed.
- All four related-information representations remain explicit.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 11 enables reuse across credentials and Schema components without conflating moderation with mutation or selecting unrestricted inheritance.

This part is ready for founder review and later assembly into the eventual `EA-05-09 — Schema and Interoperability Requirements Catalogue v1.0`.
