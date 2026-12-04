# REM-09 Part 4 — Schema and Interoperability Requirement Extraction Matrix (Sections 16–20)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 16–20 of `design-notes/09-schema-and-interoperability-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-09 sequence from `REM-09-057`.

---

## Extraction scope

This part covers Sections 16–20: semantic definition, protocol semantics versus presentation, required fields, optional fields and unknown fields.

Requirement identifiers continue at `REM-09-058`.

---

## REM-09-058 — Structural validation alone is insufficient

**Source**  
Section 16: “Structural validation alone is insufficient.”

**Requirement**  
An Application MUST NOT treat structural validation alone as sufficient to establish the semantics of a Relay Record.

**Classification**  
Semantic validation; structural validation boundary; Application interpretation.

---

## REM-09-059 — Relationship-semantics example is non-normative

**Source**  
Section 16 uses a structurally valid `friend` relationship to illustrate questions about mutual acceptance, default visibility, access, expiration and self-declaration.

**Requirement**  
**Non-normative Example:** a structurally valid relationship value may still require semantic rules for mutual acceptance, default visibility, access, expiration or self-declaration.

**Classification**  
Non-normative; illustrative semantic questions; Relationship Record.

---

## REM-09-060 — Schema semantic definition

**Source**  
Section 16: “Each schema should therefore contain a semantic definition explaining the meaning of the record and its fields.”

**Requirement**  
Each Relay Schema SHOULD contain a semantic definition explaining the meaning of the Record and its fields.

**Classification**  
Semantic definition; Record meaning; recommendation.

---

## REM-09-061 — Field meaning definition permitted

**Source**  
Section 17: “A schema may define what a field means.”

**Requirement**  
A Relay Schema MAY define the meaning of a field.

**Classification**  
Field semantics; Schema definition; permission.

---

## REM-09-062 — Schema does not prescribe a single interface

**Source**  
Section 17: “It should not prescribe a single interface.”

**Requirement**  
A Relay Schema SHOULD NOT prescribe a single Application interface.

**Classification**  
Presentation independence; Schema boundary; recommendation.

---

## REM-09-063 — Presentation examples are non-normative

**Source**  
Section 17 illustrates one post Record rendered as a feed card, blog entry, timeline item, compact notification or audio reading.

**Requirement**  
**Non-normative Examples:** different Applications may render the same post Record as a social feed card, blog entry, timeline item, compact notification or audio reading.

**Classification**  
Non-normative; illustrative presentation; Application rendering.

---

## REM-09-064 — Shared meaning without identical presentation

**Source**  
Section 17: “Interoperability requires shared meaning, not identical presentation.”

**Requirement**  
Relay interoperability MUST preserve shared Record meaning and MUST NOT require identical presentation across Applications.

**Classification**  
Interoperability; semantic consistency; presentation independence.

---

## REM-09-065 — Required-field identification

**Source**  
Section 18: “A schema must identify fields required for a valid record.”

**Requirement**  
A Relay Schema MUST identify the fields required for a valid Record.

**Classification**  
Required fields; Record validity; mandatory Schema rule.

---

## REM-09-066 — Required-field JSON is non-normative

**Source**  
Section 18 provides JSON that lists `text` and `createdAt` as required fields.

**Requirement**  
**Non-normative Example:** a Schema may express required fields through structured metadata listing fields such as `text` and `createdAt`.

**Classification**  
Non-normative; illustrative JSON; required fields.

---

## REM-09-067 — Minimal required fields

**Source**  
Section 18: “Required fields should be limited to information genuinely necessary for shared understanding.”

**Requirement**  
Required Schema fields SHOULD be limited to information genuinely necessary for shared understanding.

**Classification**  
Required-field minimisation; interoperability; recommendation.

---

## REM-09-068 — Excessive-required-field risk is non-normative

**Source**  
Section 18 explains that excessive required fields make Schemas difficult to adopt and extend.

**Requirement**  
**Non-normative Risk Analysis:** excessive required fields can make a Schema difficult to adopt and extend.

**Classification**  
Non-normative; adoption risk; Schema extensibility.

---

## REM-09-069 — Optional fields permitted

**Source**  
Section 19 states that optional fields allow richer Application behaviour without breaking basic interoperability.

**Requirement**  
A Relay Schema MAY define optional fields that support richer Application behaviour without breaking basic interoperability.

**Classification**  
Optional fields; Application behaviour; compatibility permission.

---

## REM-09-070 — Optional-field examples are non-normative

**Source**  
Section 19 lists language, content warning, location, attachments and estimated reading time as examples.

**Requirement**  
**Non-normative Examples:** optional fields may describe language, content warning, location, attachments or estimated reading time.

**Classification**  
Non-normative; illustrative optional fields; Record enrichment.

---

## REM-09-071 — Preserve unrecognised optional fields

**Source**  
Section 19 requires Applications that do not understand an optional field to preserve it.

**Requirement**  
An Application that does not understand an optional field MUST preserve that field.

**Classification**  
Unknown optional field; Application preservation; mandatory behaviour.

---

## REM-09-072 — Avoid accidental modification of unrecognised optional fields

**Source**  
Section 19 requires Applications that do not understand an optional field to avoid modifying it accidentally.

**Requirement**  
An Application that does not understand an optional field MUST NOT modify that field accidentally.

**Classification**  
Unknown optional field; mutation safety; prohibition.

---

## REM-09-073 — Avoid misrepresenting unrecognised optional fields

**Source**  
Section 19 requires Applications that do not understand an optional field to avoid misrepresenting its meaning.

**Requirement**  
An Application that does not understand an optional field MUST NOT misrepresent the field's meaning.

**Classification**  
Unknown optional field; semantic integrity; prohibition.

---

## REM-09-074 — Unknown-field policy definition

**Source**  
Section 20 states that Relay should define whether unknown fields are permitted, prohibited or permitted only inside extension containers.

**Requirement**  
Relay SHOULD define whether unknown fields are permitted, prohibited or permitted only inside extension containers.

**Classification**  
Unknown-field policy; protocol definition; recommendation.

---

## REM-09-075 — Preferred unknown-field model

**Source**  
Section 20 identifies strict validation for core fields and namespaced extensions for unknown Application-specific data as the preferred portability model.

**Requirement**  
For portability, Relay SHOULD use strict validation for core fields and namespaced extensions for unknown Application-specific data.

**Classification**  
Unknown-field model; core validation; namespaced extension recommendation.

---

## REM-09-076 — Unknown-field collision analysis is non-normative

**Source**  
Section 20 explains that the preferred model reduces collisions and prevents two Applications from assigning different meanings to the same field name.

**Requirement**  
**Non-normative Rationale:** strict core-field validation and namespaced extensions can reduce collisions and prevent Applications from assigning different meanings to the same field name.

**Classification**  
Non-normative; collision prevention; semantic consistency.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 16–20; Section 21 and later extension-container requirements are excluded.
- Relationship semantics, required-field JSON, presentation forms, optional fields and collision analysis remain non-normative examples or rationale.
- No final unknown-field syntax or extension-container format is selected.

## Numbering verification

- Previous endpoint: `REM-09-057`.
- Current range: `REM-09-058` through `REM-09-076`.
- Nineteen identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- Structural and semantic validation remain distinct.
- Preservation, mutation safety and semantic-integrity duties for unrecognised optional fields remain independently traceable.

## Normative-language verification

- Semantic definitions and required-field minimisation retain recommendation strength.
- Field-meaning definition and optional fields remain permissions.
- Required-field identification remains mandatory.
- Unrecognised optional fields remain preserved and cannot be accidentally modified or semantically misrepresented.
- The unknown-field model remains a recommendation rather than a settled grammar.

## Non-normative verification

- No relationship semantics, presentation, required-field encoding, optional-field vocabulary or unknown-field syntax is standardised.

## Editorial verification

- Shared meaning does not require identical presentation.
- Structural validity does not establish semantic validity.
- Unknown Application-specific data remains namespaced under the preferred model.
