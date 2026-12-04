# REM-09 Part 5 — Schema and Interoperability Requirement Extraction Matrix (Sections 21–25)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 21–25 of `design-notes/09-schema-and-interoperability-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-09 sequence from `REM-09-076`.

---

## Extraction scope

This part covers Sections 21–25: extension containers, core-field protection, field ownership, validation levels and validation determinism.

Requirement identifiers continue at `REM-09-077`.

---

## REM-09-077 — Extension container permitted

**Source**  
Section 21: “A record may include an extension container.”

**Requirement**  
A Relay Record MAY include an extension container.

**Classification**  
Record extension; extension container; permission.

---

## REM-09-078 — Extension-container JSON is non-normative

**Source**  
Section 21 provides JSON with namespaced analytics and accessibility extensions.

**Requirement**  
**Non-normative Example:** an extension container may hold namespaced extension objects containing Application-specific fields.

**Classification**  
Non-normative; illustrative JSON; extension container.

---

## REM-09-079 — Controlled extension namespace

**Source**  
Section 21: “Each extension must use a controlled namespace.”

**Requirement**  
Each Record extension MUST use a controlled Schema Namespace.

**Classification**  
Extension namespace; namespace control; mandatory rule.

---

## REM-09-080 — Ignore unknown extensions while preserving them

**Source**  
Section 21: “Applications may ignore unknown extensions while preserving them.”

**Requirement**  
Applications MAY ignore unknown extensions but MUST preserve any extension they ignore.

**Classification**  
Unknown extension; Application behaviour; conditional preservation.

---

## REM-09-081 — Extensions cannot override core fields

**Source**  
Section 22: “Extensions must not redefine or override core fields.”

**Requirement**  
Record extensions MUST NOT redefine or override core fields.

**Classification**  
Core-field protection; extension boundary; prohibition.

---

## REM-09-082 — Protected-core-field examples are non-normative

**Source**  
Section 22 lists `authorisedBy`, `visibility`, Record URI, `schema` and `createdAt` as fields an extension may not redefine.

**Requirement**  
**Non-normative Examples:** protected core fields may include `authorisedBy`, `visibility`, Record URI, `schema` and `createdAt`.

**Classification**  
Non-normative; illustrative protected fields; core-field protection.

---

## REM-09-083 — Security-sensitive fields remain under Record Model governance

**Source**  
Section 22: “Security-sensitive protocol fields remain governed by the Relay Record Model.”

**Requirement**  
Security-sensitive protocol fields MUST remain governed by the Relay Record Model.

**Classification**  
Security-sensitive field; Record Model; governance boundary.

---

## REM-09-084 — Introducing a field does not confer value ownership

**Source**  
Section 23 states that an Application introducing a field does not mean it owns the value stored in that field.

**Requirement**  
An Application MUST NOT be treated as owning a stored field value merely because the Application introduced that field.

**Classification**  
Field ownership; Application boundary; user Record value.

---

## REM-09-085 — Authorised update by another compatible Application

**Source**  
Section 23 states that another compatible Application may update supported fields where authorised.

**Requirement**  
A compatible Application MAY update supported fields where the update is authorised.

**Classification**  
Cross-Application editing; supported field; authorisation-qualified permission.

---

## REM-09-086 — Preserve unsupported extension fields

**Source**  
Section 23: “Unsupported extension fields should normally be preserved unchanged.”

**Requirement**  
Unsupported extension fields SHOULD normally be preserved unchanged.

**Classification**  
Unsupported field; preservation; qualified recommendation.

---

## REM-09-087 — Multiple validation levels permitted

**Source**  
Section 24: “Schema validation may occur at several levels.”

**Requirement**  
Schema validation MAY occur at multiple validation levels.

**Classification**  
Schema validation; validation levels; permission.

---

## REM-09-088 — Structural-validation scope

**Source**  
Section 24.1 defines structural validation as checking field presence and types.

**Requirement**  
Structural validation MUST be treated as checking field presence and data types.

**Classification**  
Structural validation; field presence; data type.

---

## REM-09-089 — Constraint-validation scope

**Source**  
Section 24.2 defines constraint validation as checking lengths, ranges, patterns, enumerated values and uniqueness.

**Requirement**  
Constraint validation MUST be treated as checking lengths, ranges, patterns, enumerated values and uniqueness.

**Classification**  
Constraint validation; field constraints; validation definition.

---

## REM-09-090 — Reference-validation scope

**Source**  
Section 24.3 defines reference validation as checking whether referenced identifiers and Record forms are syntactically valid.

**Requirement**  
Reference validation MUST be treated as checking whether referenced identifiers and Record forms are syntactically valid.

**Classification**  
Reference validation; identifier syntax; Record form.

---

## REM-09-091 — Semantic-validation scope

**Source**  
Section 24.4 defines semantic validation as checking Schema-defined state rules.

**Requirement**  
Semantic validation MUST be treated as checking Schema-defined state rules.

**Classification**  
Semantic validation; state rule; Schema semantics.

---

## REM-09-092 — Semantic-validation examples are non-normative

**Source**  
Section 24.4 gives reply-target, singleton-profile and immutable-credential rules as examples.

**Requirement**  
**Non-normative Examples:** semantic validation may require a reply target, prohibit duplicate singleton profiles or prohibit updates to immutable credentials.

**Classification**  
Non-normative; illustrative semantic rules; state validation.

---

## REM-09-093 — External-validation scope

**Source**  
Section 24.5 defines external validation as checking information outside the Record.

**Requirement**  
External validation MUST be treated as checking information outside the Relay Record.

**Classification**  
External validation; external information; validation definition.

---

## REM-09-094 — External-validation examples are non-normative

**Source**  
Section 24.5 lists domain resolution, credential-issuer activity and Blob safety as examples.

**Requirement**  
**Non-normative Examples:** external validation may check whether a domain resolves, a credential issuer is active or a Blob is safe.

**Classification**  
Non-normative; illustrative external checks; validation.

---

## REM-09-095 — External validation is not core Schema validity

**Source**  
Section 24.5: “External validation must not be confused with core schema validity.”

**Requirement**  
External validation MUST NOT be treated as core Schema validity.

**Classification**  
Validation boundary; external state; core Schema validity.

---

## REM-09-096 — Deterministic protocol validation

**Source**  
Section 25: “Protocol-level validation should be deterministic.”

**Requirement**  
Protocol-level Schema validation SHOULD be deterministic.

**Classification**  
Validation determinism; protocol level; recommendation.

---

## REM-09-097 — Same-input validity convergence

**Source**  
Section 25 states that two compliant implementations should reach the same validity result from the same Record, Schema, Repository state and protocol version.

**Requirement**  
Given the same Relay Record, Schema, Repository state and protocol version, two compliant implementations SHOULD reach the same validity result.

**Classification**  
Validation convergence; compliant implementation; identical inputs.

---

## REM-09-098 — Application rules do not alter core validity

**Source**  
Section 25: “Application-specific moderation or business rules should not alter core protocol validity.”

**Requirement**  
Application-specific moderation or business rules SHOULD NOT alter core protocol validity.

**Classification**  
Application policy boundary; moderation; core validity.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 21–25; Section 26 and later security-sensitive-field requirements are excluded.
- Extension JSON, protected fields, semantic rules and external checks remain non-normative examples.

## Numbering verification

- Previous endpoint: `REM-09-076`.
- Current range: `REM-09-077` through `REM-09-098`.
- Twenty-two identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- Structural, constraint, reference, semantic and external validation remain independently traceable.
- “Where authorised” and “normally” remain explicit qualifications.

## Normative-language verification

- Extension containers and multiple validation levels remain permissions.
- Ignored extensions retain mandatory preservation.
- Extensions cannot override core fields.
- Field introduction does not confer value ownership.
- Protocol validation remains recommended to be deterministic.
- Application-specific rules remain separate from core validity.

## Non-normative verification

- No extension-container encoding, protected-field vocabulary, semantic-rule set or external-check set is standardised.

## Editorial verification

- Security-sensitive fields remain governed by the Relay Record Model.
- External validation remains distinct from core Schema validity.
- Identical validation inputs converge on the same recommended validity result.
