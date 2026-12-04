# REM-09 Part 20 — Schema and Interoperability Requirement Extraction Matrix (Sections 96–100)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 96–100 of `design-notes/09-schema-and-interoperability-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-09 sequence from `REM-09-332`.

---

## Extraction scope

This part covers Sections 96–100: Schema conflict, aliases, forks, core Schema amendment and required Relay v0.1 Schema operations.

Requirement identifiers continue at `REM-09-333`.

---

## REM-09-333 — Similar Schema names may have different meanings

**Source**  
Section 96: “Two schemas may use similar names but different meanings.”

**Requirement**  
Two Schemas MAY use similar names while having different meanings.

**Classification**  
Schema conflict; similar name; semantic difference.

---

## REM-09-334 — Similar-name Schema example is non-normative

**Source**  
Section 96 illustrates two different namespaces ending in `friend.v1`.

**Requirement**  
**Non-normative Example:** Schemas in different namespaces may share a final name component such as `friend.v1`.

**Classification**  
Non-normative; illustrative name collision; Schema Namespace.

---

## REM-09-335 — No semantic equivalence from final name component

**Source**  
Section 96: “Applications must not assume semantic equivalence from the final word alone.”

**Requirement**  
Applications MUST NOT assume Schema semantic equivalence from the final Schema-name component alone.

**Classification**  
Schema conflict; semantic equivalence; Application prohibition.

---

## REM-09-336 — Use full Identifier and semantic definition

**Source**  
Section 96: “Full Schema Identifiers and semantic definitions must be used.”

**Requirement**  
Applications MUST use full Schema Identifiers and semantic definitions when determining Schema meaning.

**Classification**  
Schema identification; semantic definition; Application obligation.

---

## REM-09-337 — Schema alias relationship permitted

**Source**  
Section 97: “A registry may declare that two schema identifiers are related.”

**Requirement**  
A Schema Registry MAY declare that two Schema Identifiers are related.

**Classification**  
Schema alias; Registry declaration; permission.

---

## REM-09-338 — Alias relationships are non-normative examples

**Source**  
Section 97 lists equivalent-to, supersedes, derived-from, partially-compatible-with and translatable-to.

**Requirement**  
**Non-normative Examples:** Schema alias relationships may describe equivalence, supersession, derivation, partial compatibility or translatability.

**Classification**  
Non-normative; illustrative alias relationships; Schema Registry.

---

## REM-09-339 — Alias does not guarantee lossless conversion

**Source**  
Section 97: “An alias does not automatically guarantee lossless conversion.”

**Requirement**  
A Schema alias MUST NOT be treated as automatically guaranteeing lossless conversion.

**Classification**  
Schema alias; lossless conversion; semantic boundary.

---

## REM-09-340 — Schema fork permitted

**Source**  
Section 98 states that a Schema may be forked when the Publisher disappears, governance disagrees, a community needs different behaviour or licensing blocks continued development.

**Requirement**  
A Schema MAY be forked when the original Schema Publisher disappears, governance disagrees, a community needs different behaviour or licensing prevents continued development.

**Classification**  
Schema fork; fork condition; permission.

---

## REM-09-341 — Fork uses new namespace or Identifier

**Source**  
Section 98: “The fork must use a new namespace or identifier.”

**Requirement**  
A Schema fork MUST use a new Schema Namespace or Schema Identifier.

**Classification**  
Schema fork; namespace; identifier requirement.

---

## REM-09-342 — Fork derivation declaration permitted

**Source**  
Section 98: “It may declare derivation from the original.”

**Requirement**  
A Schema fork MAY declare derivation from the original Schema.

**Classification**  
Schema fork; derivation; permission.

---

## REM-09-343 — Existing Records retain original Schema Identifier

**Source**  
Section 98: “Existing records remain under the original schema identifier.”

**Requirement**  
Existing Records MUST remain associated with the original Schema Identifier after a Schema fork.

**Classification**  
Schema fork; existing Record; identifier continuity.

---

## REM-09-344 — No casual core Schema amendment

**Source**  
Section 99: “A core Relay schema should not be amended casually.”

**Requirement**  
A core Relay Schema SHOULD NOT be amended casually.

**Classification**  
Core Schema; amendment; stability recommendation.

---

## REM-09-345 — Core amendment considerations

**Source**  
Section 99 states that a change proposal should consider seven named factors.

**Requirement**  
A core Schema change proposal SHOULD consider interoperability impact, security, privacy, migration, existing implementations, backward compatibility and governance legitimacy.

**Classification**  
Core amendment; change review; recommendation.

---

## REM-09-346 — Core stability over rapid feature expansion

**Source**  
Section 99: “Core schema stability is more important than rapid feature expansion.”

**Requirement**  
Core Schema governance SHOULD prioritise stability over rapid feature expansion.

**Classification**  
Core stability; feature expansion; governance priority.

---

## REM-09-347 — Required operation: Resolve Schema Identifier

**Source**  
Section 100 lists `Resolve Schema Identifier` among the operations that a compliant implementation must support.

**Requirement**  
A compliant Relay v0.1 implementation MUST support an operation equivalent to resolving a Schema Identifier.

**Classification**  
v0.1 required operation; compliant implementation; Schema resolution.

---

## REM-09-348 — Required operation: Retrieve Schema definition

**Source**  
Section 100 lists `Retrieve Schema definition` among the operations that a compliant implementation must support.

**Requirement**  
A compliant Relay v0.1 implementation MUST support an operation equivalent to retrieving a Schema definition.

**Classification**  
v0.1 required operation; compliant implementation; Schema retrieval.

---

## REM-09-349 — Required operation: Verify Schema integrity

**Source**  
Section 100 lists `Verify Schema integrity` among the operations that a compliant implementation must support.

**Requirement**  
A compliant Relay v0.1 implementation MUST support an operation equivalent to verifying Schema integrity.

**Classification**  
v0.1 required operation; compliant implementation; integrity verification.

---

## REM-09-350 — Required operation: Verify Schema Publisher

**Source**  
Section 100 lists `Verify Schema Publisher` among the operations that a compliant implementation must support.

**Requirement**  
A compliant Relay v0.1 implementation MUST support an operation equivalent to verifying a Schema Publisher.

**Classification**  
v0.1 required operation; compliant implementation; Publisher verification.

---

## REM-09-351 — Required operation: Validate Record structure

**Source**  
Section 100 lists `Validate Record structure` among the operations that a compliant implementation must support.

**Requirement**  
A compliant Relay v0.1 implementation MUST support an operation equivalent to validating Record structure.

**Classification**  
v0.1 required operation; compliant implementation; structure validation.

---

## REM-09-352 — Required operation: Validate Schema constraints

**Source**  
Section 100 lists `Validate Schema constraints` among the operations that a compliant implementation must support.

**Requirement**  
A compliant Relay v0.1 implementation MUST support an operation equivalent to validating Schema constraints.

**Classification**  
v0.1 required operation; compliant implementation; constraint validation.

---

## REM-09-353 — Required operation: Preserve unknown Schema

**Source**  
Section 100 lists `Preserve unknown Schema` among the operations that a compliant implementation must support.

**Requirement**  
A compliant Relay v0.1 implementation MUST support an operation equivalent to preserving an unknown Schema.

**Classification**  
v0.1 required operation; compliant implementation; unknown Schema preservation.

---

## REM-09-354 — Required operation: Preserve unknown extensions

**Source**  
Section 100 lists `Preserve unknown extensions` among the operations that a compliant implementation must support.

**Requirement**  
A compliant Relay v0.1 implementation MUST support an operation equivalent to preserving unknown extensions.

**Classification**  
v0.1 required operation; compliant implementation; unknown extension preservation.

---

## REM-09-355 — Required operation: List supported Schemas

**Source**  
Section 100 lists `List supported Schemas` among the operations that a compliant implementation must support.

**Requirement**  
A compliant Relay v0.1 implementation MUST support an operation equivalent to listing supported Schemas.

**Classification**  
v0.1 required operation; compliant implementation; support discovery.

---

## REM-09-356 — Required operation: Declare support level

**Source**  
Section 100 lists `Declare support level` among the operations that a compliant implementation must support.

**Requirement**  
A compliant Relay v0.1 implementation MUST support an operation equivalent to declaring a support level.

**Classification**  
v0.1 required operation; compliant implementation; support declaration.

---

## REM-09-357 — Required operation: Publish Application Schema

**Source**  
Section 100 lists `Publish Application Schema` among the operations that a compliant implementation must support.

**Requirement**  
A compliant Relay v0.1 implementation MUST support an operation equivalent to publishing an Application Schema.

**Classification**  
v0.1 required operation; compliant implementation; Application Schema publication.

---

## REM-09-358 — Required operation: Publish Schema revision

**Source**  
Section 100 lists `Publish Schema revision` among the operations that a compliant implementation must support.

**Requirement**  
A compliant Relay v0.1 implementation MUST support an operation equivalent to publishing a Schema revision.

**Classification**  
v0.1 required operation; compliant implementation; revision publication.

---

## REM-09-359 — Required operation: Publish major Schema version

**Source**  
Section 100 lists `Publish major Schema version` among the operations that a compliant implementation must support.

**Requirement**  
A compliant Relay v0.1 implementation MUST support an operation equivalent to publishing a major Schema version.

**Classification**  
v0.1 required operation; compliant implementation; major-version publication.

---

## REM-09-360 — Required operation: Mark Schema deprecated

**Source**  
Section 100 lists `Mark Schema deprecated` among the operations that a compliant implementation must support.

**Requirement**  
A compliant Relay v0.1 implementation MUST support an operation equivalent to marking a Schema deprecated.

**Classification**  
v0.1 required operation; compliant implementation; deprecation.

---

## REM-09-361 — Required operation: Read compatibility declaration

**Source**  
Section 100 lists `Read compatibility declaration` among the operations that a compliant implementation must support.

**Requirement**  
A compliant Relay v0.1 implementation MUST support an operation equivalent to reading a compatibility declaration.

**Classification**  
v0.1 required operation; compliant implementation; compatibility declaration.

---

## REM-09-362 — Required operation: Translate Record through explicit profile

**Source**  
Section 100 lists `Translate Record through explicit profile` among the operations that a compliant implementation must support.

**Requirement**  
A compliant Relay v0.1 implementation MUST support an operation equivalent to translating a Record through an explicit Translation Profile.

**Classification**  
v0.1 required operation; compliant implementation; explicit translation.

---

## REM-09-363 — Required operation: Record translation provenance

**Source**  
Section 100 lists `Record translation provenance` among the operations that a compliant implementation must support.

**Requirement**  
A compliant Relay v0.1 implementation MUST support an operation equivalent to recording translation provenance.

**Classification**  
v0.1 required operation; compliant implementation; translation provenance.

---

## REM-09-364 — Required operation: Export Schema references

**Source**  
Section 100 lists `Export Schema references` among the operations that a compliant implementation must support.

**Requirement**  
A compliant Relay v0.1 implementation MUST support an operation equivalent to exporting Schema references.

**Classification**  
v0.1 required operation; compliant implementation; Schema-reference export.

---

## REM-09-365 — Required operation: Import Schema references

**Source**  
Section 100 lists `Import Schema references` among the operations that a compliant implementation must support.

**Requirement**  
A compliant Relay v0.1 implementation MUST support an operation equivalent to importing Schema references.

**Classification**  
v0.1 required operation; compliant implementation; Schema-reference import.

---

## REM-09-366 — Required operation: Detect conflicting Schema definitions

**Source**  
Section 100 lists `Detect conflicting Schema definitions` among the operations that a compliant implementation must support.

**Requirement**  
A compliant Relay v0.1 implementation MUST support an operation equivalent to detecting conflicting Schema definitions.

**Classification**  
v0.1 required operation; compliant implementation; conflict detection.

---

## REM-09-367 — Required operation: Run Schema conformance fixtures

**Source**  
Section 100 lists `Run Schema conformance fixtures` among the operations that a compliant implementation must support.

**Requirement**  
A compliant Relay v0.1 implementation MUST support an operation equivalent to running Schema conformance fixtures.

**Classification**  
v0.1 required operation; compliant implementation; conformance fixtures.

---

## REM-09-368 — First-reference shared Registry limitation permitted

**Source**  
Section 100: “A shared automated schema registry may be limited in the first reference implementation.”

**Requirement**  
A shared automated Schema Registry MAY be limited in the first reference implementation.

**Classification**  
Reference implementation; Schema Registry; deferral permission.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 96–100; Section 101 and later Schema invariants are excluded.
- Similar-name and alias-relationship strings remain non-normative examples.

## Numbering verification

- Previous endpoint: `REM-09-332`.
- Current range: `REM-09-333` through `REM-09-368`.
- Thirty-six identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All fork conditions and amendment considerations remain represented, and all twenty-one required operations are individually traceable.
- Existing Records retain their original Schema Identifier after a fork.

## Normative-language verification

- Similar names, aliases, forks and derivation declarations remain permissions.
- Full Schema Identifiers and semantic definitions remain mandatory.
- Alias relationships do not guarantee lossless conversion.
- Core amendments retain stability-oriented recommendations.
- All required v0.1 operations retain mandatory strength.

## Non-normative verification

- No alias vocabulary, fork procedure, amendment process or operation endpoint design is selected.

## Editorial verification

- Schema names do not establish semantic equivalence.
- Forks use new identity without rewriting existing Record history.
- A limited first-reference Registry does not weaken mandatory operation coverage.
