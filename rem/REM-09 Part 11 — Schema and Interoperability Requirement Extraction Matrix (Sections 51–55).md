# REM-09 Part 11 — Schema and Interoperability Requirement Extraction Matrix (Sections 51–55)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 51–55 of `design-notes/09-schema-and-interoperability-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-09 sequence from `REM-09-188`.

---

## Extraction scope

This part covers Sections 51–55: credential Schemas, moderation Schemas, Schema inheritance, Schema composition, and embedded versus referenced objects.

Requirement identifiers continue at `REM-09-189`.

---

## REM-09-189 — External credential reference permitted

**Source**  
Section 51: “Relay may reference externally issued credentials.”

**Requirement**  
Relay MAY reference externally issued credentials.

**Classification**  
Credential reference; external issuer; permission.

---

## REM-09-190 — Credential-Schema distinctions

**Source**  
Section 51 states that the Schema should distinguish eight named credential concepts.

**Requirement**  
A credential Schema SHOULD distinguish credential content, issuer, subject, holder, issuance, expiration, revocation and verification method.

**Classification**  
Credential Schema; semantic distinctions; recommendation.

---

## REM-09-191 — Avoid incompatible credential system

**Source**  
Section 51 states that Relay should avoid inventing a separate incompatible credential system where an established format can be referenced safely.

**Requirement**  
Relay SHOULD avoid inventing a separate incompatible credential system where an established credential format can be referenced safely.

**Classification**  
Credential interoperability; established format; safety-qualified recommendation.

---

## REM-09-192 — Moderation labels remain separate Records

**Source**  
Section 52: “Moderation labels should remain separate records.”

**Requirement**  
Moderation labels SHOULD remain separate Relay Records.

**Classification**  
Moderation Schema; separate Record; recommendation.

---

## REM-09-193 — Moderation fields are non-normative examples

**Source**  
Section 52 lists issuer, subject, label, severity, reason code, issue time, expiration and appeal reference as possible fields.

**Requirement**  
**Non-normative Examples:** a moderation Schema may define issuer, subject, label, severity, reason code, issue time, expiration or appeal-reference fields.

**Classification**  
Non-normative; illustrative moderation fields; moderation Schema.

---

## REM-09-194 — Moderation Record does not modify target Record

**Source**  
Section 52: “It must not modify the target record.”

**Requirement**  
A moderation Record MUST NOT modify its target Record.

**Classification**  
Moderation boundary; target Record; prohibition.

---

## REM-09-195 — Application moderation trust choice

**Source**  
Section 52 states that Applications remain free to choose which moderation Schemas and issuers they trust.

**Requirement**  
Applications MAY choose which moderation Schemas and issuers they trust.

**Classification**  
Application trust policy; moderation issuer; permission.

---

## REM-09-196 — Limited Schema inheritance permitted

**Source**  
Section 53: “Relay may support limited schema inheritance.”

**Requirement**  
Relay MAY support limited Schema inheritance.

**Classification**  
Schema inheritance; limited support; permission.

---

## REM-09-197 — Inheritance syntax is non-normative

**Source**  
Section 53 illustrates a photo-post Schema extending a core post Schema.

**Requirement**  
**Non-normative Example:** a specialised Schema may declare that it extends a core Schema.

**Classification**  
Non-normative; illustrative inheritance; specialised Schema.

---

## REM-09-198 — Compatible field addition through inheritance

**Source**  
Section 53 states that inheritance may allow an Application to add fields while retaining compatibility with the base type.

**Requirement**  
Schema inheritance MAY allow an Application to add fields while retaining compatibility with the base Schema type.

**Classification**  
Schema inheritance; field extension; compatibility permission.

---

## REM-09-199 — Inheritance complexity is non-normative analysis

**Source**  
Section 53 notes that inheritance can become complex and ambiguous.

**Requirement**  
**Non-normative Risk Analysis:** unrestricted Schema inheritance can create complexity and ambiguity.

**Classification**  
Non-normative; inheritance risk; Schema design.

---

## REM-09-200 — v0.1 composition preference permitted

**Source**  
Section 53 states that Relay v0.1 may prefer composition and extensions over unrestricted inheritance.

**Requirement**  
Relay v0.1 MAY prefer Schema composition and extensions over unrestricted inheritance.

**Classification**  
v0.1; Schema design preference; permission.

---

## REM-09-201 — Reusable Schema component reference permitted

**Source**  
Section 54: “A record may reference reusable schema components.”

**Requirement**  
A Relay Record MAY reference reusable Schema components.

**Classification**  
Schema composition; reusable component; permission.

---

## REM-09-202 — Reusable-component examples are non-normative

**Source**  
Section 54 lists media object, postal address, language tag, person reference, rights declaration and date range as examples.

**Requirement**  
**Non-normative Examples:** reusable Schema components may describe a media object, postal address, language tag, person reference, rights declaration or date range.

**Classification**  
Non-normative; illustrative reusable components; Schema composition.

---

## REM-09-203 — Component-reuse benefit is non-normative analysis

**Source**  
Section 54 explains that reusable components reduce duplication and inconsistent definitions.

**Requirement**  
**Non-normative Rationale:** reusable Schema components can reduce duplication and inconsistent definitions.

**Classification**  
Non-normative; component reuse; consistency rationale.

---

## REM-09-204 — Component versioning and integrity addressing

**Source**  
Section 54: “Components must also be versioned and integrity-addressed.”

**Requirement**  
Reusable Schema components MUST be versioned and integrity-addressed.

**Classification**  
Schema component; versioning; integrity addressing.

---

## REM-09-205 — Related-information representation definition

**Source**  
Section 55 states that a Schema should define whether related information is embedded, referenced, represented as a Blob or represented as a Relationship.

**Requirement**  
A Relay Schema SHOULD define whether related information is embedded in the Record, referenced as another Record, represented as a Blob or represented as a Relationship.

**Classification**  
Object representation; Schema definition; recommendation.

---

## REM-09-206 — Project embedding and reference example is non-normative

**Source**  
Section 55 illustrates a project embedding title and summary while referencing contributors, media and related articles.

**Requirement**  
**Non-normative Example:** a project Record may embed title and summary while referencing contributors, media and related articles.

**Classification**  
Non-normative; illustrative composition; project Record.

---

## REM-09-207 — Avoid unnecessary shared-object duplication

**Source**  
Section 55: “Shared objects should not be duplicated unnecessarily.”

**Requirement**  
Shared objects SHOULD NOT be duplicated unnecessarily.

**Classification**  
Shared object; duplication avoidance; recommendation.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 51–55; Section 56 and later Record-granularity requirements are excluded.
- Moderation fields, inheritance syntax, reusable components and project composition remain non-normative examples.
- Inheritance complexity and component-reuse benefits remain non-normative analysis.

## Numbering verification

- Previous endpoint: `REM-09-188`.
- Current range: `REM-09-189` through `REM-09-207`.
- Nineteen identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All eight credential distinctions and all four related-information representations remain represented.
- “Where ... safely,” limited inheritance and unnecessary duplication retain their qualifications.

## Normative-language verification

- External credential references, Application trust choice, inheritance, composition and reusable references remain permissions.
- Moderation labels remain separate and cannot modify their target Record.
- Reusable components remain versioned and integrity-addressed.
- Related-information representation retains recommendation strength.

## Non-normative verification

- No credential format, moderation vocabulary, inheritance syntax, component vocabulary or composition pattern is standardised.

## Editorial verification

- Established credential formats remain preferred where safely referenceable.
- Moderation policy remains Application-selectable.
- Composition and extensions remain available without unrestricted inheritance.
