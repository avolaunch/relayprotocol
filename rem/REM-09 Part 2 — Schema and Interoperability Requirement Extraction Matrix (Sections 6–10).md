# REM-09 Part 2 — Schema and Interoperability Requirement Extraction Matrix (Sections 6–10)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 6–10 of `design-notes/09-schema-and-interoperability-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-09 sequence from `REM-09-022`.

---

## Extraction scope

This part covers Sections 6–10: Namespace ownership, Relay core namespace, Application namespace, Schema version and major version.

Requirement identifiers continue at `REM-09-023`.

---

## REM-09-023 — Namespace-authority proof

**Source**  
Section 6: “A Schema Publisher should be able to prove authority over its namespace.”

**Requirement**  
A Schema Publisher SHOULD be able to prove authority over its Schema Namespace.

**Classification**  
Schema Publisher; namespace authority; proof recommendation.

---

## REM-09-024 — Namespace-proof methods are non-normative examples

**Source**  
Section 6 gives DNS, a well-known file, a signed namespace declaration and Relay Identity verification as examples for linking a namespace to a domain.

**Requirement**  
**Non-normative Examples:** a Schema Publisher may prove namespace authority through DNS, a well-known file, a signed namespace declaration or Relay Identity verification.

**Classification**  
Non-normative; namespace proof; illustrative methods.

---

## REM-09-025 — No cross-publisher namespace replacement

**Source**  
Section 6: “A provider must not allow one publisher to silently define or replace schemas under another publisher’s namespace.”

**Requirement**  
A Provider MUST NOT allow one Schema Publisher to silently define or replace Schemas under another Schema Publisher's namespace.

**Classification**  
Namespace isolation; Provider obligation; publisher authority.

---

## REM-09-026 — Relay core namespace reservation

**Source**  
Section 7 states that `com.relay` is reserved for core protocol schemas.

**Requirement**  
The `com.relay` Schema Namespace MUST be reserved for core Relay protocol Schemas.

**Classification**  
Core namespace; reservation; protocol schemas.

---

## REM-09-027 — Minimal core-schema scope

**Source**  
Section 7: “Core schemas should be limited to concepts necessary for interoperability.”

**Requirement**  
Core Relay Schemas SHOULD be limited to concepts necessary for interoperability.

**Classification**  
Minimal core; interoperability; recommendation.

---

## REM-09-028 — Candidate core Schemas are non-normative examples

**Source**  
Section 7 lists profile, post, article, relationship, permission, moderation and credential-reference identifiers as possible core Schemas.

**Requirement**  
**Non-normative Examples:** possible core Relay Schemas may describe profiles, posts, articles, follow or subscription relationships, permission grants, moderation labels or credential references.

**Classification**  
Non-normative; illustrative core Schemas; core namespace.

---

## REM-09-029 — Core namespace avoids universal feature standardisation

**Source**  
Section 7: “The Relay core namespace should not attempt to standardise every possible application feature.”

**Requirement**  
The Relay core Schema Namespace SHOULD NOT attempt to standardise every possible Application feature.

**Classification**  
Minimal core; Application extensibility; recommendation against overreach.

---

## REM-09-030 — Core over-expansion risk is non-normative analysis

**Source**  
Section 7 explains that over-expansion would turn the protocol into a central product-design authority.

**Requirement**  
**Non-normative Risk Analysis:** over-expanding core Schemas could turn Relay into a central product-design authority.

**Classification**  
Non-normative; governance risk; core-schema scope.

---

## REM-09-031 — Application-defined Schemas permitted

**Source**  
Section 8: “Applications may define their own schemas.”

**Requirement**  
Applications MAY define their own Relay Schemas.

**Classification**  
Application namespace; Schema definition; permission.

---

## REM-09-032 — Application-Schema examples are non-normative

**Source**  
Section 8 provides an example identifier and lists design documents, game saves, musical projects, preferences, workflows and industry Records.

**Requirement**  
**Non-normative Examples:** an Application-defined Schema may represent design documents, game saves, musical projects, Application preferences, specialised workflows or industry Records.

**Classification**  
Non-normative; illustrative Application Schemas; extensibility.

---

## REM-09-033 — Provider preservation of uninterpreted Application Records

**Source**  
Section 8: “A Relay Provider must be able to preserve these records even when it cannot interpret them fully.”

**Requirement**  
A Relay Provider MUST be able to preserve Records using Application-defined Schemas even when the Provider cannot interpret those Records fully.

**Classification**  
Opaque preservation; Provider obligation; Application Schema.

---

## REM-09-034 — Explicit Schema version

**Source**  
Section 9: “A schema must declare an explicit version.”

**Requirement**  
A Relay Schema MUST declare an explicit version.

**Classification**  
Schema version; explicit declaration; mandatory metadata.

---

## REM-09-035 — Schema-version categories

**Source**  
Section 9 states that Relay should distinguish major version, minor revision and editorial revision.

**Requirement**  
Relay SHOULD distinguish a Schema major version, minor revision and editorial revision.

**Classification**  
Schema versioning; revision categories; recommendation.

---

## REM-09-036 — Major version changes Schema Identifier

**Source**  
Section 9: “A major version changes the schema identifier.”

**Requirement**  
A new Schema major version MUST change the Schema Identifier.

**Classification**  
Major version; Schema Identifier; version boundary.

---

## REM-09-037 — Schema-version examples are non-normative

**Source**  
Section 9 illustrates major versions with `com.relay.post.v1` and `com.relay.post.v2`.

**Requirement**  
**Non-normative Example:** major Schema versions may be represented by identifiers such as `com.relay.post.v1` and `com.relay.post.v2`.

**Classification**  
Non-normative; illustrative version syntax; Schema Identifier.

---

## REM-09-038 — Non-breaking revisions retain major identifier

**Source**  
Section 9 states that minor or editorial updates may retain the same major identifier where they do not break compatibility.

**Requirement**  
A minor or editorial Schema update MAY retain the same major Schema Identifier where the update does not break compatibility.

**Classification**  
Minor revision; editorial revision; compatibility-qualified permission.

---

## REM-09-039 — New major version for possible misinterpretation

**Source**  
Section 10: “A new major version is required when a schema change may cause an existing compliant application to misinterpret a record.”

**Requirement**  
A Schema Publisher MUST issue a new major Schema version when a Schema change may cause an existing compliant Application to misinterpret a Record.

**Classification**  
Major version; Application interpretation; breaking change.

---

## REM-09-040 — Breaking-change examples are non-normative

**Source**  
Section 10 lists removing a required field and changing field meaning, type, visibility, authorship, uniqueness, mutability or security-sensitive behaviour as examples.

**Requirement**  
**Non-normative Examples:** a breaking Schema change may remove a required field or change a field's meaning, type, visibility semantics, authorship semantics, uniqueness rules, mutability rules or security-sensitive behaviour.

**Classification**  
Non-normative; illustrative breaking changes; major version.

---

## REM-09-041 — Major Schema versions coexist

**Source**  
Section 10: “Major versions must coexist.”

**Requirement**  
Major versions of a Relay Schema MUST coexist.

**Classification**  
Version coexistence; major Schema version; mandatory interoperability.

---

## REM-09-042 — New major version does not invalidate prior version

**Source**  
Section 10: “Publishing v2 must not make valid v1 records invalid.”

**Requirement**  
Publishing a new major Schema version MUST NOT make Records valid under a prior major version invalid.

**Classification**  
Backward validity; major version; historical Record preservation.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 6–10; Section 11 and later minor-revision requirements are excluded.
- Namespace-proof methods, candidate core Schemas, Application-Schema examples, version strings and breaking-change lists remain non-normative.

## Numbering verification

- Previous endpoint: `REM-09-022`.
- Current range: `REM-09-023` through `REM-09-042`.
- Twenty identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- Namespace authority, core scope, Application extensibility and version boundaries remain independently traceable.
- The “where they do not break compatibility” qualification remains explicit.

## Normative-language verification

- Namespace proof and minimal core scope retain recommendation strength.
- Cross-publisher replacement remains prohibited.
- Application-defined Schemas remain permitted and Providers remain required to preserve uninterpreted Records.
- Major-version changes, coexistence and prior-version validity retain mandatory strength.

## Non-normative verification

- No namespace proof mechanism, core Schema set, Application Schema vocabulary, version syntax or exhaustive breaking-change taxonomy is selected.

## Editorial verification

- Core namespace reservation does not become universal feature standardisation.
- Schema authorship and namespace authority remain protected across Providers.
- Publishing a new major version does not invalidate valid historical Records.
