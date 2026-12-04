# EA-05-09 — Schema and Interoperability Requirements Catalogue

## Part 20 — Schema Conflict, Aliases, Forks, Core Amendment and Required Operations

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Schema and Interoperability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines conflict-safe Schema interpretation, alias and fork boundaries, core-amendment discipline and the complete required Relay v0.1 Schema-operation surface.

The authoritative design source remains `design-notes/09-schema-and-interoperability-model.md`.

---

# 2. Scope

This part covers Sections 96–100 and `REM-09-333–368`. Section 101 and later Schema invariants are deferred.

---

# 3. Requirements

---

## REL-SCH-249

### Title

Similar Schema Names

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

Two Schemas **MAY** use similar names while having different meanings.

### Rationale

Names do not establish shared semantics.

### Source

- REM-09-333
- `design-notes/09-schema-and-interoperability-model.md`, Section 96

### Related Invariants

- CI-10

---

## REL-SCH-250

### Title

No Equivalence from Final Name Component

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

Applications **MUST NOT** assume Schema semantic equivalence from the final Schema-name component alone.

### Rationale

Namespace and definition, not a trailing label, determine meaning.

### Source

- REM-09-335
- `design-notes/09-schema-and-interoperability-model.md`, Section 96

### Related Invariants

- CI-10

---

## REL-SCH-251

### Title

Full Identifier and Semantic Definition

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Applications **MUST** use full Schema Identifiers and semantic definitions when determining Schema meaning.

### Rationale

Complete identity and semantics prevent name-collision reinterpretation.

### Source

- REM-09-336
- `design-notes/09-schema-and-interoperability-model.md`, Section 96

### Related Invariants

- CI-05
- CI-10

---

## REL-SCH-252

### Title

Registry Alias Declaration

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A Schema Registry **MAY** declare that two Schema Identifiers are related.

### Rationale

A registry can expose a relationship without collapsing distinct identities.

### Source

- REM-09-337
- `design-notes/09-schema-and-interoperability-model.md`, Section 97

### Related Invariants

- CI-10

---

## REL-SCH-253

### Title

Alias Conversion Boundary

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

A Schema alias **MUST NOT** be treated as automatically guaranteeing lossless conversion.

### Rationale

Related Schemas may remain semantically or structurally non-equivalent.

### Source

- REM-09-339
- `design-notes/09-schema-and-interoperability-model.md`, Section 97

### Related Invariants

- CI-09
- CI-10

---

## REL-SCH-254

### Title

Schema Fork Conditions

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A Schema **MAY** be forked when the original Schema Publisher disappears, governance disagrees, a community needs different behaviour or licensing prevents continued development.

### Rationale

Forking preserves evolution when the original line cannot serve the community.

### Source

- REM-09-340
- `design-notes/09-schema-and-interoperability-model.md`, Section 98

### Related Invariants

- CI-04
- CI-10

---

## REL-SCH-255

### Title

Fork Identity

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

A Schema fork **MUST** use a new Schema Namespace or Schema Identifier.

### Rationale

A fork must not silently appropriate the original identity.

### Source

- REM-09-341
- `design-notes/09-schema-and-interoperability-model.md`, Section 98

### Related Invariants

- CI-05
- CI-10

---

## REL-SCH-256

### Title

Fork Derivation Declaration

**Level:** Interoperability

**Normative Keyword:** **MAY**

### Statement

A Schema fork **MAY** declare derivation from the original Schema.

### Rationale

Explicit derivation can preserve lineage without claiming identity.

### Source

- REM-09-342
- `design-notes/09-schema-and-interoperability-model.md`, Section 98

### Related Invariants

- CI-10

---

## REL-SCH-257

### Title

Existing Record Identity after Fork

**Level:** Constitutional

**Normative Keyword:** **MUST**

### Statement

Existing Records **MUST** remain associated with the original Schema Identifier after a Schema fork.

### Rationale

Forking must not rewrite historical Record meaning or identity.

### Source

- REM-09-343
- `design-notes/09-schema-and-interoperability-model.md`, Section 98

### Related Invariants

- CI-05
- CI-09

---

## REL-SCH-258

### Title

Core Schema Amendment Restraint

**Level:** Governance

**Normative Keyword:** **SHOULD NOT**

### Statement

A core Relay Schema **SHOULD NOT** be amended casually.

### Rationale

Core stability protects broad interoperability.

### Source

- REM-09-344
- `design-notes/09-schema-and-interoperability-model.md`, Section 99

### Related Invariants

- CI-10

---

## REL-SCH-259

### Title

Core Schema Change Considerations

**Level:** Governance

**Normative Keyword:** **SHOULD**

### Statement

A core Schema change proposal **SHOULD** consider interoperability impact, security, privacy, migration, existing implementations, backward compatibility and governance legitimacy.

### Rationale

All seven considerations expose ecosystem and user consequences before amendment.

### Source

- REM-09-345
- `design-notes/09-schema-and-interoperability-model.md`, Section 99

### Related Invariants

- CI-08
- CI-10
- CI-12

---

## REL-SCH-260

### Title

Core Stability Priority

**Level:** Governance

**Normative Keyword:** **SHOULD**

### Statement

Core Schema governance **SHOULD** prioritise stability over rapid feature expansion.

### Rationale

A small stable core is more portable than a rapidly changing one.

### Source

- REM-09-346
- `design-notes/09-schema-and-interoperability-model.md`, Section 99

### Related Invariants

- CI-10

---

## REL-SCH-261

### Title

Resolve Schema Identifier

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to resolving a Schema Identifier.

### Rationale

This operation is an individually traceable part of the mandatory v0.1 Schema capability surface.

### Source

- REM-09-347
- `design-notes/09-schema-and-interoperability-model.md`, Section 100

### Related Invariants

- CI-08
- CI-12

---

## REL-SCH-262

### Title

Retrieve Schema Definition

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to retrieving a Schema definition.

### Rationale

This operation is an individually traceable part of the mandatory v0.1 Schema capability surface.

### Source

- REM-09-348
- `design-notes/09-schema-and-interoperability-model.md`, Section 100

### Related Invariants

- CI-08
- CI-12

---

## REL-SCH-263

### Title

Verify Schema Integrity

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to verifying Schema integrity.

### Rationale

This operation is an individually traceable part of the mandatory v0.1 Schema capability surface.

### Source

- REM-09-349
- `design-notes/09-schema-and-interoperability-model.md`, Section 100

### Related Invariants

- CI-08
- CI-12

---

## REL-SCH-264

### Title

Verify Schema Publisher

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to verifying a Schema Publisher.

### Rationale

This operation is an individually traceable part of the mandatory v0.1 Schema capability surface.

### Source

- REM-09-350
- `design-notes/09-schema-and-interoperability-model.md`, Section 100

### Related Invariants

- CI-08
- CI-12

---

## REL-SCH-265

### Title

Validate Record Structure

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to validating Record structure.

### Rationale

This operation is an individually traceable part of the mandatory v0.1 Schema capability surface.

### Source

- REM-09-351
- `design-notes/09-schema-and-interoperability-model.md`, Section 100

### Related Invariants

- CI-08
- CI-12

---

## REL-SCH-266

### Title

Validate Schema Constraints

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to validating Schema constraints.

### Rationale

This operation is an individually traceable part of the mandatory v0.1 Schema capability surface.

### Source

- REM-09-352
- `design-notes/09-schema-and-interoperability-model.md`, Section 100

### Related Invariants

- CI-08
- CI-12

---

## REL-SCH-267

### Title

Preserve Unknown Schema

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to preserving an unknown Schema.

### Rationale

This operation is an individually traceable part of the mandatory v0.1 Schema capability surface.

### Source

- REM-09-353
- `design-notes/09-schema-and-interoperability-model.md`, Section 100

### Related Invariants

- CI-08
- CI-12

---

## REL-SCH-268

### Title

Preserve Unknown Extensions

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to preserving unknown extensions.

### Rationale

This operation is an individually traceable part of the mandatory v0.1 Schema capability surface.

### Source

- REM-09-354
- `design-notes/09-schema-and-interoperability-model.md`, Section 100

### Related Invariants

- CI-08
- CI-12

---

## REL-SCH-269

### Title

List Supported Schemas

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to listing supported Schemas.

### Rationale

This operation is an individually traceable part of the mandatory v0.1 Schema capability surface.

### Source

- REM-09-355
- `design-notes/09-schema-and-interoperability-model.md`, Section 100

### Related Invariants

- CI-08
- CI-12

---

## REL-SCH-270

### Title

Declare Support Level

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to declaring a support level.

### Rationale

This operation is an individually traceable part of the mandatory v0.1 Schema capability surface.

### Source

- REM-09-356
- `design-notes/09-schema-and-interoperability-model.md`, Section 100

### Related Invariants

- CI-08
- CI-12

---

## REL-SCH-271

### Title

Publish Application Schema

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to publishing an Application Schema.

### Rationale

This operation is an individually traceable part of the mandatory v0.1 Schema capability surface.

### Source

- REM-09-357
- `design-notes/09-schema-and-interoperability-model.md`, Section 100

### Related Invariants

- CI-08
- CI-12

---

## REL-SCH-272

### Title

Publish Schema Revision

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to publishing a Schema revision.

### Rationale

This operation is an individually traceable part of the mandatory v0.1 Schema capability surface.

### Source

- REM-09-358
- `design-notes/09-schema-and-interoperability-model.md`, Section 100

### Related Invariants

- CI-08
- CI-12

---

## REL-SCH-273

### Title

Publish Major Schema Version

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to publishing a major Schema version.

### Rationale

This operation is an individually traceable part of the mandatory v0.1 Schema capability surface.

### Source

- REM-09-359
- `design-notes/09-schema-and-interoperability-model.md`, Section 100

### Related Invariants

- CI-08
- CI-12

---

## REL-SCH-274

### Title

Mark Schema Deprecated

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to marking a Schema deprecated.

### Rationale

This operation is an individually traceable part of the mandatory v0.1 Schema capability surface.

### Source

- REM-09-360
- `design-notes/09-schema-and-interoperability-model.md`, Section 100

### Related Invariants

- CI-08
- CI-12

---

## REL-SCH-275

### Title

Read Compatibility Declaration

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to reading a compatibility declaration.

### Rationale

This operation is an individually traceable part of the mandatory v0.1 Schema capability surface.

### Source

- REM-09-361
- `design-notes/09-schema-and-interoperability-model.md`, Section 100

### Related Invariants

- CI-08
- CI-12

---

## REL-SCH-276

### Title

Translate through Explicit Profile

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to translating a Record through an explicit Translation Profile.

### Rationale

This operation is an individually traceable part of the mandatory v0.1 Schema capability surface.

### Source

- REM-09-362
- `design-notes/09-schema-and-interoperability-model.md`, Section 100

### Related Invariants

- CI-08
- CI-12

---

## REL-SCH-277

### Title

Record Translation Provenance

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to recording translation provenance.

### Rationale

This operation is an individually traceable part of the mandatory v0.1 Schema capability surface.

### Source

- REM-09-363
- `design-notes/09-schema-and-interoperability-model.md`, Section 100

### Related Invariants

- CI-08
- CI-12

---

## REL-SCH-278

### Title

Export Schema References

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to exporting Schema references.

### Rationale

This operation is an individually traceable part of the mandatory v0.1 Schema capability surface.

### Source

- REM-09-364
- `design-notes/09-schema-and-interoperability-model.md`, Section 100

### Related Invariants

- CI-08
- CI-12

---

## REL-SCH-279

### Title

Import Schema References

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to importing Schema references.

### Rationale

This operation is an individually traceable part of the mandatory v0.1 Schema capability surface.

### Source

- REM-09-365
- `design-notes/09-schema-and-interoperability-model.md`, Section 100

### Related Invariants

- CI-08
- CI-12

---

## REL-SCH-280

### Title

Detect Conflicting Definitions

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to detecting conflicting Schema definitions.

### Rationale

This operation is an individually traceable part of the mandatory v0.1 Schema capability surface.

### Source

- REM-09-366
- `design-notes/09-schema-and-interoperability-model.md`, Section 100

### Related Invariants

- CI-08
- CI-12

---

## REL-SCH-281

### Title

Run Conformance Fixtures

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

A compliant Relay v0.1 implementation **MUST** support an operation equivalent to running Schema conformance fixtures.

### Rationale

This operation is an individually traceable part of the mandatory v0.1 Schema capability surface.

### Source

- REM-09-367
- `design-notes/09-schema-and-interoperability-model.md`, Section 100

### Related Invariants

- CI-08
- CI-12

---

## REL-SCH-282

### Title

First-Reference Shared Registry Limitation

**Level:** Implementation

**Normative Keyword:** **MAY**

### Statement

A shared automated Schema Registry **MAY** be limited in the first reference implementation.

### Rationale

Registry automation can be staged without weakening the mandatory operation surface.

### Source

- REM-09-368
- `design-notes/09-schema-and-interoperability-model.md`, Section 100

### Related Invariants

- CI-04
- CI-12

---

# 4. Non-Normative Material Accounting

`REM-09-334` remains a non-normative similar-final-name example. `REM-09-338` remains a non-normative list of possible alias relationships. Neither list defines semantic equivalence, a closed alias vocabulary or lossless conversion.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-09-333–368` appears in a Source field. The two examples remain non-normative. All four fork conditions, seven core-amendment considerations and twenty-one required operations remain explicit and individually traceable.

---

# 6. Editorial QA

- Coverage: Sections 96–100; `REM-09-333–368`.
- Numbering: `REL-SCH-249–282`, continuous after `REL-SCH-248`.
- Similar names and aliases do not establish semantic equivalence or lossless conversion.
- Forks receive new identity while existing Records retain the original Schema Identifier.
- Core-amendment strength and all seven considerations are preserved.
- All twenty-one required v0.1 operations retain **MUST** strength.
- The first-reference Registry limitation does not weaken operation coverage.
- Every requirement cites verified REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 20 preserves distinct Schema identity and complete v0.1 operation coverage without selecting alias syntax, fork procedure, governance process, registry architecture or endpoint design.

This part is ready for founder review and later assembly into the eventual `EA-05-09 — Schema and Interoperability Requirements Catalogue v1.0`.
