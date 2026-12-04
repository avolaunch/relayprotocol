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

## REM-09-347 — Required v0.1 Schema operations

**Source**  
Section 100 states that a compliant implementation must support twenty-one named operations.

**Requirement**  
A compliant Relay v0.1 implementation MUST support operations equivalent to:

1. resolving a Schema Identifier;
2. retrieving a Schema definition;
3. verifying Schema integrity;
4. verifying a Schema Publisher;
5. validating Record structure;
6. validating Schema constraints;
7. preserving an unknown Schema;
8. preserving unknown extensions;
9. listing supported Schemas;
10. declaring a support level;
11. publishing an Application Schema;
12. publishing a Schema revision;
13. publishing a major Schema version;
14. marking a Schema deprecated;
15. reading a compatibility declaration;
16. translating a Record through an explicit Translation Profile;
17. recording translation provenance;
18. exporting Schema references;
19. importing Schema references;
20. detecting conflicting Schema definitions; and
21. running Schema conformance fixtures.

**Classification**  
v0.1 operations; compliant implementation; mandatory capability set.

---

## REM-09-348 — First-reference shared Registry limitation permitted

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
- Current range: `REM-09-333` through `REM-09-348`.
- Sixteen identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All fork conditions, amendment considerations and twenty-one required operations remain represented.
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
