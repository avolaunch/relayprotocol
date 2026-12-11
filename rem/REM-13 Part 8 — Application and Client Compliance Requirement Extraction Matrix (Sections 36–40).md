# REM-13 Part 8 — Application and Client Compliance Requirement Extraction Matrix (Sections 36–40)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 36–40 of `design-notes/13-application-and-client-compliance-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-13 sequence from `REM-13-101`.

---

## Extraction scope

This part covers portable extension Schemas, extension openness, proprietary binary formats, extension degradation and deliberate compatibility sabotage.

Requirement identifiers continue at `REM-13-102`.

---

## REM-13-102 — Portable extension Schemas

**Source**  
Section 36 permits Applications to define portable extension Schemas for specialised functionality.

**Requirement**  
Applications **MAY** define portable extension Schemas for specialised functionality.

**Classification**  
Application extension; portable Schema; specialised functionality; permission.

---

## REM-13-103 — Extension-Schema identifiers are non-normative examples

**Source**  
Section 36 provides illustrative extension-Schema identifiers.

**Requirement**  
**Non-normative Examples:** portable extension Schemas may identify editor revisions, design canvases or workflow rules through namespaced versioned identifiers.

**Classification**  
Non-normative; extension Schema; identifier; illustrative functionality.

---

## REM-13-104 — Recommended extension-Schema publication material

**Source**  
Section 36 lists material an Application should publish for an extension Schema.

**Requirement**  
For an extension Schema, an Application **SHOULD** publish:

1. Schema definition;
2. documentation;
3. version history;
4. integrity hash;
5. examples;
6. migration guidance; and
7. security considerations.

**Classification**  
Extension Schema; publication; documentation; versioning; integrity; migration; security.

---

## REM-13-105 — No secret permission to interpret published extensions

**Source**  
Section 37 prohibits requiring secret permission merely to interpret user-owned Records encoded in a published Relay extension Schema.

**Requirement**  
An Application **MUST NOT** require competing Applications to obtain secret permission merely to interpret user-owned Records encoded in a published Relay extension Schema.

**Classification**  
Extension openness; competing Application; user-owned Record; secret permission; prohibition.

---

## REM-13-106 — Retained intellectual property in Application assets

**Source**  
Section 37 permits an Application to retain intellectual property in listed Application assets.

**Requirement**  
An Application **MAY** retain intellectual property in its:

1. implementation;
2. interface;
3. algorithms; and
4. services.

**Classification**  
Intellectual property; implementation; interface; algorithm; service; permission.

---

## REM-13-107 — No undocumented Schema secrecy as canonical lock-in

**Source**  
Section 37 prohibits undocumented Schema secrecy as the primary lock-in mechanism for canonical user Records.

**Requirement**  
An Application **MUST NOT** use undocumented Schema secrecy as the primary lock-in mechanism for canonical user Records.

**Classification**  
Extension openness; undocumented Schema; canonical Record; lock-in; prohibition.

---

## REM-13-108 — Justified proprietary binary formats

**Source**  
Section 38 permits proprietary binary formats where justified.

**Requirement**  
An Application **MAY** use proprietary binary formats where justified.

**Classification**  
Proprietary format; binary format; justification; permission.

---

## REM-13-109 — Proprietary-format disclosure

**Source**  
Section 38 lists disclosures required for a proprietary binary format.

**Requirement**  
When using a proprietary binary format, an Application **MUST** disclose:

1. format version;
2. whether documentation exists;
3. whether other Applications may implement it;
4. export alternatives;
5. conversion limitations; and
6. what becomes non-portable.

**Classification**  
Proprietary format; disclosure; version; documentation; export; conversion; portability.

---

## REM-13-110 — Provider preservation of associated proprietary-format Blob

**Source**  
Section 38 requires the Provider to preserve the Blob associated with a proprietary format.

**Requirement**  
The Provider **MUST** preserve the Blob associated with a proprietary binary format.

**Classification**  
Proprietary format; Blob; Provider preservation.

---

## REM-13-111 — Underlying-core display when an extension is unsupported

**Source**  
Section 39 permits another Application to display the underlying core Record when it cannot interpret an extension.

**Requirement**  
If an Application cannot interpret an extension, it **MAY** still display the underlying core Record.

**Classification**  
Extension degradation; unsupported extension; core Record; permission.

---

## REM-13-112 — Core-and-extension degradation example is non-normative

**Source**  
Section 39 illustrates a readable and editable core article with a preserved but unsupported collaborative revision layer.

**Requirement**  
**Non-normative Example:** an Application may read and edit a core Record while preserving an unsupported Application-specific extension layer.

**Classification**  
Non-normative; extension degradation; portable core; preserve-only support.

---

## REM-13-113 — Unsupported extension must not block portable core

**Source**  
Section 39 prohibits an unsupported extension from preventing access to the portable core unless technically unavoidable.

**Requirement**  
An unsupported extension **MUST NOT** prevent access to the portable core unless that prevention is technically unavoidable.

**Classification**  
Extension degradation; portable core; access; technical-unavoidability exception.

---

## REM-13-114 — No deliberate compatibility sabotage

**Source**  
Section 40 lists deliberate compatibility-sabotage behaviour an Application must not perform.

**Requirement**  
An Application **MUST NOT** intentionally:

1. generate malformed Records to block other Clients;
2. encrypt ordinary public Records solely to prevent interoperability;
3. change undocumented fields to break competitors;
4. misuse extensions to override core semantics; or
5. create unstable identifiers that fail outside the Application.

**Classification**  
Compatibility sabotage; malformed Record; encryption; undocumented field; extension; unstable identifier; prohibition.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 36–40; Section 41 and later local-state requirements are excluded.
- Example Schema identifiers and core-plus-extension behaviour remain non-normative.
- No namespace syntax, Schema language, proprietary format, intellectual-property rule or degradation interface is selected.

## Numbering verification

- Previous endpoint: `REM-13-101`.
- Current range: `REM-13-102` through `REM-13-114`.
- Thirteen identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All seven recommended publication materials, four retained intellectual-property categories, six proprietary-format disclosures and five sabotage prohibitions remain represented.
- Proprietary implementation rights remain distinct from openness of user-owned canonical Records.

## Normative-language verification

- Portable extension creation and justified proprietary formats remain permitted.
- Extension documentation retains SHOULD strength.
- Secret interpretive permission and undocumented Schema lock-in remain prohibited.
- Blob preservation remains mandatory despite proprietary format use.
- Portable-core access retains the “unless technically unavoidable” exception.
- Deliberate sabotage retains intentionality and purpose qualifications.

## Non-normative verification

- Example Schema names and degradation presentation generate no selected identifier, feature type or interface.

## Editorial verification

- Proprietary intellectual property remains permitted in implementation, interface, algorithms and services.
- Format documentation availability is disclosed rather than universally mandated.
- Unsupported extension handling does not require extension interpretation.
