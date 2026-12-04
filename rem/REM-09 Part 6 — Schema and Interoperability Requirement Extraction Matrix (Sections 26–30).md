# REM-09 Part 6 — Schema and Interoperability Requirement Extraction Matrix (Sections 26–30)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 26–30 of `design-notes/09-schema-and-interoperability-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-09 sequence from `REM-09-098`.

---

## Extraction scope

This part covers Sections 26–30: security-sensitive fields, safe rendering, Schema compatibility, Application support levels and Provider support levels.

Requirement identifiers continue at `REM-09-099`.

---

## REM-09-099 — Identify security-sensitive fields

**Source**  
Section 26: “Schemas should identify security-sensitive fields.”

**Requirement**  
Relay Schemas SHOULD identify security-sensitive fields.

**Classification**  
Security-sensitive field; Schema metadata; recommendation.

---

## REM-09-100 — Security-sensitive-field examples are non-normative

**Source**  
Section 26 lists visibility, audience, authority, executable content, links, encryption metadata, HTML, script references and automatic actions as examples.

**Requirement**  
**Non-normative Examples:** security-sensitive fields may concern visibility, audience, authority, executable content, external links, encryption metadata, embedded HTML, script references or automatic actions.

**Classification**  
Non-normative; illustrative security-sensitive fields; Schema security.

---

## REM-09-101 — Unknown security-sensitive field support claim prohibition

**Source**  
Section 26: “Applications must not ignore an unknown security-sensitive field while presenting the record as fully supported.”

**Requirement**  
An Application MUST NOT ignore an unknown security-sensitive field while presenting the Relay Record as fully supported.

**Classification**  
Support claim; unknown security-sensitive field; Application prohibition.

---

## REM-09-102 — Safe responses to unknown security-sensitive fields

**Source**  
Section 26 states that Applications may reject creation, preserve without rendering, display a safe reduced mode or require a newer implementation.

**Requirement**  
When an Application encounters an unknown security-sensitive field, it MAY reject Record creation, preserve the Record without rendering it, display the Record in a safe reduced mode or require a newer implementation.

**Classification**  
Security-sensitive field; safe handling; Application permission.

---

## REM-09-103 — Structurally valid Record may contain unsafe content

**Source**  
Section 27: “A structurally valid record may contain unsafe content.”

**Requirement**  
A structurally valid Relay Record MAY contain unsafe content.

**Classification**  
Structural validation boundary; unsafe content; security consideration.

---

## REM-09-104 — Safe content handling

**Source**  
Section 27 states that Applications must safely handle HTML, scripts, embedded resources, attachments, links, rich text and executable document formats.

**Requirement**  
Applications MUST safely handle HTML, scripts, embedded resources, file attachments, links, rich text and executable document formats.

**Classification**  
Safe rendering; content handling; Application obligation.

---

## REM-09-105 — Schema content description permitted

**Source**  
Section 27: “The schema may describe content.”

**Requirement**  
A Relay Schema MAY describe Record content.

**Classification**  
Content description; Schema semantics; permission.

---

## REM-09-106 — Schema does not replace secure rendering

**Source**  
Section 27 states that a Schema does not eliminate the need for secure rendering and content sanitisation.

**Requirement**  
Applications MUST perform secure rendering and content sanitisation where required, even when the Relay Schema describes the content.

**Classification**  
Secure rendering; content sanitisation; Schema boundary.

---

## REM-09-107 — Schema compatibility declaration

**Source**  
Section 28: “A schema should declare compatibility information.”

**Requirement**  
A Relay Schema SHOULD declare compatibility information.

**Classification**  
Schema compatibility; compatibility declaration; recommendation.

---

## REM-09-108 — Compatibility relationships are non-normative examples

**Source**  
Section 28 lists backward-compatible, forward-preservable, read-compatible, write-compatible, convertible and incompatible as possible relationships.

**Requirement**  
**Non-normative Examples:** Schema compatibility information may describe backward compatibility, forward preservation, read compatibility, write compatibility, convertibility or incompatibility.

**Classification**  
Non-normative; illustrative compatibility relationships; Schema metadata.

---

## REM-09-109 — Multiple Application support levels permitted

**Source**  
Section 28: “An application may support a schema at one of several levels.”

**Requirement**  
An Application MAY support a Relay Schema at one of multiple support levels.

**Classification**  
Application support; Schema compatibility; permission.

---

## REM-09-110 — Application support-level declaration

**Source**  
Section 29: “A Relay Application should be able to declare” its support level.

**Requirement**  
A Relay Application SHOULD be able to declare its support level for a Relay Schema.

**Classification**  
Application capability declaration; Schema support; recommendation.

---

## REM-09-111 — Full-support semantics

**Source**  
Section 29 defines full support as correctly reading, creating, updating, preserving, validating and rendering the Schema.

**Requirement**  
An Application claiming full support for a Schema MUST be able to read, create, update, preserve and validate its Records and render them correctly.

**Classification**  
Full support; Application capability; support-claim semantics.

---

## REM-09-112 — Read-only-support semantics

**Source**  
Section 29 defines read-only support as interpreting and displaying Records without safely editing them.

**Requirement**  
An Application claiming read-only support for a Schema MUST be able to interpret and display its Records and MUST NOT claim safe editing support.

**Classification**  
Read-only support; interpretation; editing boundary.

---

## REM-09-113 — Preserve-only-support semantics

**Source**  
Section 29 defines preserve-only support as storing and migrating a Schema without alteration despite not understanding it.

**Requirement**  
An Application claiming preserve-only support for a Schema MUST be able to store and migrate its Records without alteration even when it does not understand the Schema.

**Classification**  
Preserve-only support; opaque preservation; migration.

---

## REM-09-114 — Converted-support semantics

**Source**  
Section 29 defines converted support as transforming the Schema into another supported representation.

**Requirement**  
An Application claiming converted support for a Schema MUST be able to transform its Records into another supported representation.

**Classification**  
Converted support; transformation; Application capability.

---

## REM-09-115 — Unsupported-level semantics

**Source**  
Section 29 defines unsupported as inability to process the Record safely.

**Requirement**  
An Application MUST classify a Schema as unsupported when it cannot safely process Records using that Schema.

**Classification**  
Unsupported level; safe processing; Application classification.

---

## REM-09-116 — Unsupported Records not discarded

**Source**  
Section 29: “Unsupported records must not be discarded from the repository.”

**Requirement**  
Unsupported Relay Records MUST NOT be discarded from the Repository.

**Classification**  
Unsupported Record; Repository preservation; prohibition.

---

## REM-09-117 — Provider support-level declaration permitted

**Source**  
Section 30 states that a Relay Provider may similarly declare support levels.

**Requirement**  
A Relay Provider MAY declare its support level for a Relay Schema.

**Classification**  
Provider capability declaration; Schema support; permission.

---

## REM-09-118 — Provider support-level labels are non-normative

**Source**  
Section 30 lists validate-and-serve, serve-only, preserve-only and unsupported-security-model labels.

**Requirement**  
**Non-normative Examples:** Provider Schema support may be described as validate-and-serve, serve-only, preserve-only or unsupported-security-model.

**Classification**  
Non-normative; illustrative Provider support levels; capability vocabulary.

---

## REM-09-119 — Provider preservation without user interface

**Source**  
Section 30: “A provider may preserve records without presenting a user interface for them.”

**Requirement**  
A Relay Provider MAY preserve Records without presenting a user interface for those Records.

**Classification**  
Provider preservation; user-interface independence; permission.

---

## REM-09-120 — Unknown-Schema preservation required for portability compliance

**Source**  
Section 30: “A provider that cannot preserve unknown schemas does not satisfy Relay portability requirements.”

**Requirement**  
A Relay Provider MUST be able to preserve Records using unknown Schemas to satisfy Relay portability requirements.

**Classification**  
Provider compliance; unknown Schema; portability requirement.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 26–30; Section 31 and later preservation requirements are excluded.
- Security-field lists, compatibility relationships and Provider support labels remain non-normative examples.

## Numbering verification

- Previous endpoint: `REM-09-098`.
- Current range: `REM-09-099` through `REM-09-120`.
- Twenty-two identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- Full, read-only, preserve-only, converted and unsupported Application levels remain independently traceable.
- Safe handling, sanitisation and support-claim boundaries remain distinct.

## Normative-language verification

- Schema security and compatibility declarations retain recommendation strength.
- Safe content handling remains mandatory.
- Unknown security-sensitive fields cannot be ignored under a full-support claim.
- Unsupported Records cannot be discarded.
- Providers must preserve unknown Schemas to satisfy portability requirements.

## Non-normative verification

- No security-sensitive-field vocabulary, compatibility vocabulary or Provider support-level vocabulary is standardised.

## Editorial verification

- Structural validity remains distinct from content safety.
- Schema content descriptions do not replace secure rendering.
- Preservation remains possible without a Provider user interface.
