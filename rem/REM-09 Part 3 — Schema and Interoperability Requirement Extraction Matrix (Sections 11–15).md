# REM-09 Part 3 — Schema and Interoperability Requirement Extraction Matrix (Sections 11–15)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 11–15 of `design-notes/09-schema-and-interoperability-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-09 sequence from `REM-09-042`.

---

## Extraction scope

This part covers Sections 11–15: minor revision, Schema immutability, Schema integrity, Schema definition and machine-readable structure.

Requirement identifiers continue at `REM-09-043`.

---

## REM-09-043 — Minor-revision changes permitted

**Source**  
Section 11 states that a minor revision may add optional fields, clarify constraints, add non-breaking enumeration values, improve documentation or add optional extension points.

**Requirement**  
A minor Schema revision MAY add optional fields, clarify constraints, add non-breaking enumerated values, improve documentation or add optional extension points.

**Classification**  
Minor revision; non-breaking change; permission.

---

## REM-09-044 — Unknown optional fields ignored unless security-critical

**Source**  
Section 11: “Applications supporting the schema should ignore unknown optional fields unless the schema marks them as security-critical.”

**Requirement**  
Applications supporting a Schema SHOULD ignore unknown optional fields unless the Schema marks those fields as security-critical.

**Classification**  
Forward compatibility; unknown optional field; security-critical exception.

---

## REM-09-045 — No silent rewrite of published Schema version

**Source**  
Section 12: “A published schema version must not be silently rewritten.”

**Requirement**  
A published Schema version MUST NOT be silently rewritten.

**Classification**  
Schema immutability; published version; prohibition.

---

## REM-09-046 — Material change requires new revision or major version

**Source**  
Section 12 states that if meaning or validation rules change materially, the publisher must issue a new revision or new major version.

**Requirement**  
If a Schema's meaning or validation rules change materially, the Schema Publisher MUST issue a new Schema revision or new major version.

**Classification**  
Material change; Schema Publisher; versioning obligation.

---

## REM-09-047 — Historical validation against applicable Schema

**Source**  
Section 12: “Historical records must remain verifiable against the schema definition that applied when they were accepted.”

**Requirement**  
Historical Relay Records MUST remain verifiable against the Schema definition that applied when they were accepted.

**Classification**  
Historical verification; applicable Schema definition; Record validity.

---

## REM-09-048 — Publisher cannot invalidate history by definition replacement

**Source**  
Section 12 states that a publisher must not be able to invalidate historical Records by replacing the online definition with different rules.

**Requirement**  
A Schema Publisher MUST NOT be able to invalidate historical Relay Records by replacing the online Schema definition with different rules.

**Classification**  
Historical integrity; Schema replacement; publisher authority boundary.

---

## REM-09-049 — Schema integrity hash

**Source**  
Section 13: “Every schema definition should have a cryptographic integrity hash.”

**Requirement**  
Every Schema definition SHOULD have a cryptographic integrity hash.

**Classification**  
Schema integrity; cryptographic hash; recommendation.

---

## REM-09-050 — Integrity-hash examples are non-normative

**Source**  
Section 13 provides an illustrative SHA-256 value and JSON containing Schema Identifier, revision and hash.

**Requirement**  
**Non-normative Examples:** a Schema integrity hash may use a SHA-256-form string, and a Record may represent Schema Identifier, revision and hash in structured metadata.

**Classification**  
Non-normative; illustrative hash and JSON; Schema integrity.

---

## REM-09-051 — Record or Commit Schema references

**Source**  
Section 13 states that a Record or Commit may reference Schema Identifier, Schema revision and Schema hash.

**Requirement**  
A Relay Record or Commit MAY reference the Schema Identifier, Schema revision and Schema integrity hash.

**Classification**  
Record metadata; Commit metadata; Schema reference permission.

---

## REM-09-052 — Historical validation benefit is non-normative analysis

**Source**  
Section 13 explains that Schema references enable historical validation even after registry or publisher infrastructure changes.

**Requirement**  
**Non-normative Rationale:** retaining Schema Identifier, revision and hash can enable historical validation when registry or Schema Publisher infrastructure changes.

**Classification**  
Non-normative; historical validation; infrastructure change.

---

## REM-09-053 — Schema-definition content

**Source**  
Section 14 states that a Schema definition should contain twenty named content categories.

**Requirement**  
A Schema definition SHOULD contain:

1. Schema Identifier;
2. title;
3. description;
4. Schema Publisher;
5. version;
6. publication date;
7. field definitions;
8. required fields;
9. allowed data types;
10. validation constraints;
11. default visibility rules;
12. mutability rules;
13. uniqueness rules;
14. reference rules;
15. Blob rules;
16. compatibility declaration;
17. extension points;
18. security considerations;
19. human-readable documentation;
20. integrity hash; and
21. publisher signature.

**Classification**  
Schema definition; recommended metadata; validation and semantics.

**Notes**  
The source list contains twenty-one items when publisher signature is counted independently; this extraction preserves every listed item rather than the prose count.

---

## REM-09-054 — Machine-readable Schema language

**Source**  
Section 15: “Relay v0.1 should use a machine-readable schema language.”

**Requirement**  
Relay v0.1 SHOULD use a machine-readable Schema language.

**Classification**  
v0.1; Schema language; recommendation.

---

## REM-09-055 — Required Schema-language capabilities

**Source**  
Section 15 states that the Schema language must support fifteen named structural and Relay-specific capabilities.

**Requirement**  
The Schema language MUST support:

1. objects;
2. arrays;
3. strings;
4. numbers;
5. booleans;
6. nullability;
7. enumerated values;
8. pattern constraints;
9. length constraints;
10. date and time types;
11. Relay Identifiers;
12. Record URIs;
13. Blob Identifiers;
14. references; and
15. extensions.

**Classification**  
Schema language; required capabilities; machine-readable structure.

---

## REM-09-056 — Final Schema language remains open

**Source**  
Section 15: “The final schema language remains open.”

**Requirement**  
**Open Question / Deferred Design:** the final Relay Schema language remains unresolved.

**Classification**  
Unresolved; Schema language; design selection.

---

## REM-09-057 — JSON-compatible starting point is non-normative

**Source**  
Section 15: “A JSON-compatible schema system is the likely starting point.”

**Requirement**  
**Non-normative Design Direction:** a JSON-compatible Schema system is a likely starting point for Relay v0.1.

**Classification**  
Non-normative; likely implementation direction; Schema language.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 11–15; Section 16 and later semantic-definition requirements are excluded.
- Hash strings, JSON representation and JSON-compatible starting-point language remain non-normative.
- The final Schema language remains explicitly unresolved.

## Numbering verification

- Previous endpoint: `REM-09-042`.
- Current range: `REM-09-043` through `REM-09-057`.
- Fifteen identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- Published-Schema immutability, historical verification and publisher authority boundaries remain independently traceable.
- Every listed Schema-definition and Schema-language capability remains represented.

## Normative-language verification

- Minor-revision changes and Schema references remain permissions.
- Unknown optional fields retain the security-critical exception.
- Silent rewrites and historical invalidation remain prohibited.
- Schema-definition content and integrity hashes retain recommendation strength.
- Machine-readable capability support remains mandatory.

## Non-normative and unresolved verification

- No integrity-hash algorithm, metadata encoding or final Schema language is selected.
- The JSON-compatible starting point remains non-normative.

## Editorial verification

- Historical Records remain verifiable against the Schema definition applicable at acceptance.
- Publisher infrastructure changes cannot rewrite historical validation.
- The source's complete Schema-definition list is preserved.
