# REM-12 Part 18 — Provider Compliance Requirement Extraction Matrix (Sections 86–90)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 86–90 of `design-notes/12-provider-compliance-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-12 sequence from `REM-12-186`.

---

## Extraction scope

This part covers version deprecation, backward preservation, Provider-specific extensions, conformance-suite participation and qualified test-environment support.

Requirement identifiers continue at `REM-12-187`.

---

## REM-12-187 — Version-deprecation transition measures

**Source**  
Section 86 lists measures the Provider should take before ending support for a Relay version.

**Requirement**  
Before ending support for a Relay version, a Provider **SHOULD**:

1. publish notice;
2. provide migration guidance;
3. maintain export access;
4. identify affected Schemas and Applications; and
5. provide a reasonable transition path.

**Classification**  
Version compliance; deprecation; transition measure; recommendation.

---

## REM-12-188 — No deletion justification from ended active support

**Source**  
Section 87 states that ending active support for an old Schema or protocol version must not justify deleting valid user Records.

**Requirement**  
Ending active support for an old Schema or Relay version **MUST NOT** justify deleting valid user Records.

**Classification**  
Version compliance; ended support; valid Record; deletion prohibition.

---

## REM-12-189 — Preserve or export unsupported valid Records

**Source**  
Section 87 states that the Provider should preserve or export valid Records even where it can no longer fully operate them.

**Requirement**  
A Provider **SHOULD** preserve or export valid Records even where it can no longer fully operate them.

**Classification**  
Version compliance; backward preservation; unsupported Record; recommendation.

---

## REM-12-190 — Provider-extension properties

**Source**  
Section 88 lists required properties of Provider-specific extensions.

**Requirement**  
A Provider-specific extension **MUST** be:

1. namespaced;
2. documented;
3. optional where possible;
4. preserved during export; and
5. distinguishable from core Relay behaviour.

**Classification**  
Extension compliance; Provider extension; namespace; export preservation.

---

## REM-12-191 — No proprietary extension represented as Relay core

**Source**  
Section 88 states that a Provider must not call a proprietary extension part of Relay core.

**Requirement**  
A Provider **MUST NOT** represent a proprietary extension as part of Relay core.

**Classification**  
Extension compliance; proprietary extension; Relay core; representation prohibition.

---

## REM-12-192 — Relevant conformance-suite participation

**Source**  
Section 89 states that a Provider claiming Relay compliance must run or submit to the relevant conformance suite.

**Requirement**  
A Provider claiming Relay compliance **MUST** run or submit to the relevant conformance suite.

**Classification**  
Conformance compliance; compliance claim; conformance suite.

---

## REM-12-193 — Practical Provider test environment

**Source**  
Section 90 states that Providers should expose a test or sandbox environment where practical.

**Requirement**  
A Provider **SHOULD** expose a test or sandbox environment where practical.

**Classification**  
Conformance compliance; test environment; sandbox; qualified recommendation.

---

## REM-12-194 — Test-environment capability support

**Source**  
Section 90 lists capabilities the test environment should support.

**Requirement**  
A Provider test environment **SHOULD** support:

1. disposable Identities;
2. test migrations;
3. test Applications;
4. test Events;
5. failure simulation; and
6. Schema fixtures.

**Classification**  
Conformance compliance; test environment; test capability; recommendation.

---

## REM-12-195 — No sandbox-only proof of production compliance

**Source**  
Section 90 states that sandbox behaviour must not be represented as proof of production compliance without production-relevant validation.

**Requirement**  
Sandbox behaviour **MUST NOT** be represented as proof that production is Relay-compliant without production-relevant validation.

**Classification**  
Conformance compliance; sandbox; production validation; representation prohibition.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 86–90; Section 91 and later conformance-report requirements are excluded.
- No deprecation interval, transition mechanism, extension namespace syntax, conformance suite, sandbox design or production-validation method is selected.
- Deprecation measures, backward preservation and sandbox support retain source-level **SHOULD** strength.
- Extension optionality remains qualified by possibility and test-environment exposure remains qualified by practicality.

## Numbering verification

- Previous endpoint: `REM-12-186`.
- Current range: `REM-12-187` through `REM-12-195`.
- Nine identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All deprecation, backward-preservation, extension, suite-participation and sandbox controls remain represented.
- Conformance-suite participation remains separate from illustrative test coverage and sandbox limitations.

## Normative-language verification

- Version retirement includes recommended notice, migration, export and transition measures.
- Ending active support cannot justify deleting valid user Records.
- Provider extensions remain namespaced, documented, export-preserved and distinguishable from Relay core.
- Compliance claims require participation in the relevant conformance suite.
- Sandbox results do not prove production compliance without production-relevant validation.

## Non-normative verification

- Identifier preservation, unknown-Schema preservation, Record round-trip, Commit verification, export completeness, migration, revocation enforcement, Event-gap recovery, fork detection, Application replacement and source-token invalidation remain non-normative examples of possible conformance tests.
- No illustrative deprecation, extension or sandbox workflow has been introduced.

## Editorial verification

- Relay, Provider, Schema, Application, Record, Identity, Event and Commit terminology follows established capitalisation.
- “Reasonable,” “where possible,” “relevant,” “where practical,” and production-validation qualifications remain intact.
- No unsupported test mandate, extension format or production-certification rule has been added.
