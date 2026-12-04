# REM-09 Part 17 — Schema and Interoperability Requirement Extraction Matrix (Sections 81–85)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 81–85 of `design-notes/09-schema-and-interoperability-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-09 sequence from `REM-09-293`.

---

## Extraction scope

This part covers Sections 81–85: Schema relationships with Permission Grants, visibility, rights, provenance and AI declarations.

Requirement identifiers continue at `REM-09-294`.

---

## REM-09-294 — Permission Grants reference Schemas or collections

**Source**  
Section 81: “Permission Grants should reference schemas or collections.”

**Requirement**  
Permission Grants SHOULD reference Schemas or collections.

**Classification**  
Permission Grant; Schema or collection scope; recommendation.

---

## REM-09-295 — Schema-scoped permission examples are non-normative

**Source**  
Section 81 illustrates read, create and preserve permissions scoped to named Schemas.

**Requirement**  
**Non-normative Examples:** a Permission Grant may authorise reading, creating or preserving Records scoped to a named Schema.

**Classification**  
Non-normative; illustrative permission scope; Schema access.

---

## REM-09-296 — No automatic access to unrelated Schemas

**Source**  
Section 81: “Permission to access one schema must not automatically grant access to unrelated schemas in the same repository.”

**Requirement**  
Permission to access one Schema MUST NOT automatically grant access to unrelated Schemas in the same Repository.

**Classification**  
Permission isolation; unrelated Schema; Repository access.

---

## REM-09-297 — Visibility classifications permitted

**Source**  
Section 82: “Schemas may define allowed visibility classifications.”

**Requirement**  
Relay Schemas MAY define allowed visibility classifications.

**Classification**  
Schema visibility; allowed classification; permission.

---

## REM-09-298 — Visibility rules are non-normative examples

**Source**  
Section 82 illustrates public-profile, private-recovery and moderation-label visibility rules.

**Requirement**  
**Non-normative Examples:** a public profile may allow public or restricted visibility, a private recovery Record may prohibit public visibility, and a moderation label may default to public while restricting evidence.

**Classification**  
Non-normative; illustrative visibility rules; Schema policy.

---

## REM-09-299 — Reject forbidden visibility state

**Source**  
Section 82: “The repository must reject visibility states forbidden by the schema.”

**Requirement**  
The Repository MUST reject a visibility state forbidden by the Schema.

**Classification**  
Repository validation; Schema visibility; mandatory rejection.

---

## REM-09-300 — Structured usage-rights fields permitted

**Source**  
Section 83: “A schema may support structured usage-rights fields.”

**Requirement**  
A Relay Schema MAY support structured usage-rights fields.

**Classification**  
Usage rights; structured field; permission.

---

## REM-09-301 — Usage-rights Schema semantics

**Source**  
Section 83 states that a Schema should define five named usage-rights properties.

**Requirement**  
A Schema supporting usage rights SHOULD define the allowed rights vocabulary, inheritance rules, whether rights apply to Blobs, whether rights may be changed and how external licences are referenced.

**Classification**  
Usage rights; Schema semantics; recommendation.

---

## REM-09-302 — Visibility and rights remain separate

**Source**  
Section 83: “Visibility and rights remain separate.”

**Requirement**  
Visibility and usage rights MUST be treated as separate concepts.

**Classification**  
Conceptual separation; visibility; usage rights.

---

## REM-09-303 — Provenance declaration modes

**Source**  
Section 84 states that Schemas should indicate whether provenance is optional, required, issuer-signed, Application-attested or user-declared.

**Requirement**  
Relay Schemas SHOULD indicate whether provenance is optional, required, issuer-signed, Application-attested or user-declared.

**Classification**  
Provenance; declaration mode; recommendation.

---

## REM-09-304 — Stronger provenance for high-trust assertions permitted

**Source**  
Section 84 states that high-trust assertions may require stronger provenance than ordinary posts.

**Requirement**  
High-trust assertions MAY require stronger provenance than ordinary posts.

**Classification**  
High-trust assertion; provenance strength; permission.

---

## REM-09-305 — Creation-method declarations permitted

**Source**  
Section 85 states that Schemas may support creation-method declarations.

**Requirement**  
Relay Schemas MAY support creation-method declarations.

**Classification**  
Creation method; Schema declaration; permission.

---

## REM-09-306 — Creation-method values are non-normative examples

**Source**  
Section 85 lists human-created, human-assisted, AI-assisted, AI-generated, automated and unknown values.

**Requirement**  
**Non-normative Examples:** creation-method declarations may use values such as human-created, human-assisted, AI-assisted, AI-generated, automated or unknown.

**Classification**  
Non-normative; illustrative creation methods; AI declaration.

---

## REM-09-307 — Creation-method declaration metadata

**Source**  
Section 85 states that the Schema should identify four named properties.

**Requirement**  
A Schema supporting creation-method declarations SHOULD identify who made the declaration, whether evidence is included, whether the field is self-declared and whether tools are listed.

**Classification**  
Creation-method declaration; evidence; Schema metadata.

---

## REM-09-308 — No sole content-analysis inference of authorship mode

**Source**  
Section 85: “Relay should not infer authorship mode solely from content analysis.”

**Requirement**  
Relay SHOULD NOT infer authorship mode solely from content analysis.

**Classification**  
Authorship mode; content analysis; recommendation against sole inference.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 81–85; Section 86 and later localisation requirements are excluded.
- Permission strings, visibility policies and creation-method values remain non-normative examples.

## Numbering verification

- Previous endpoint: `REM-09-293`.
- Current range: `REM-09-294` through `REM-09-308`.
- Fifteen identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All five rights semantics, five provenance modes and four creation-declaration properties remain represented.
- “Solely” remains explicit in the content-analysis inference boundary.

## Normative-language verification

- Permission Grants retain Schema or collection scoping recommendations.
- Access to one Schema does not grant unrelated access.
- Visibility and rights fields remain permitted but separate.
- Repositories reject forbidden visibility states.
- High-trust assertions may require stronger provenance.
- Creation-method support remains optional.

## Non-normative verification

- No permission string, visibility classification, rights vocabulary, provenance vocabulary or creation-method vocabulary is standardised.

## Editorial verification

- Permission scope does not expand implicitly across Schemas.
- Visibility and rights remain distinct.
- Authorship mode is not inferred solely from content analysis.
