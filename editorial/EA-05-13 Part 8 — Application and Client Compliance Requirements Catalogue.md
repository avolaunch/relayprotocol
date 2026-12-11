# EA-05-13 — Application and Client Compliance Requirements Catalogue

## Part 8 — Extension Openness, Proprietary Formats and Degradation

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Application and Client Compliance  
**Status:** Founder Review Draft

---

# 1. Purpose

This part defines portable extension Schemas, extension openness, proprietary-format disclosure, graceful extension degradation and deliberate compatibility sabotage.

The authoritative design source remains `design-notes/13-application-and-client-compliance-model.md`.

---

# 2. Scope

This part covers Sections 36–40 and `REM-13-102–114`. Section 41 and later local-state requirements are deferred.

---

# 3. Requirements

---

## REL-CLI-097

### Title

Portable extension Schemas

**Level:** Architectural

**Normative Keyword:** **MAY**

### Statement

Applications **MAY** define portable extension Schemas for specialised functionality.

### Rationale

This requirement permits differentiated extension and format choices while preserving open interpretation, portable core access and cross-Application compatibility.

### Source

- REM-13-102
- `design-notes/13-application-and-client-compliance-model.md`, Sections 36–40

### Related Invariants

- CI-04
- CI-09
- CI-12

---

## REL-CLI-098

### Title

Recommended extension-Schema publication material

**Level:** Conformance

**Normative Keyword:** **SHOULD**

### Statement

For an extension Schema, an Application **SHOULD** publish:

1. Schema definition;
2. documentation;
3. version history;
4. integrity hash;
5. examples;
6. migration guidance; and
7. security considerations.

### Rationale

This requirement permits differentiated extension and format choices while preserving open interpretation, portable core access and cross-Application compatibility.

### Source

- REM-13-104
- `design-notes/13-application-and-client-compliance-model.md`, Sections 36–40

### Related Invariants

- CI-04
- CI-09
- CI-12

---

## REL-CLI-099

### Title

No secret permission to interpret published extensions

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** require competing Applications to obtain secret permission merely to interpret user-owned Records encoded in a published Relay extension Schema.

### Rationale

This requirement permits differentiated extension and format choices while preserving open interpretation, portable core access and cross-Application compatibility.

### Source

- REM-13-105
- `design-notes/13-application-and-client-compliance-model.md`, Sections 36–40

### Related Invariants

- CI-04
- CI-09
- CI-12

---

## REL-CLI-100

### Title

Retained intellectual property in Application assets

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

An Application **MAY** retain intellectual property in its:

1. implementation;
2. interface;
3. algorithms; and
4. services.

### Rationale

This requirement permits differentiated extension and format choices while preserving open interpretation, portable core access and cross-Application compatibility.

### Source

- REM-13-106
- `design-notes/13-application-and-client-compliance-model.md`, Sections 36–40

### Related Invariants

- CI-04
- CI-09
- CI-12

---

## REL-CLI-101

### Title

No undocumented Schema secrecy as canonical lock-in

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** use undocumented Schema secrecy as the primary lock-in mechanism for canonical user Records.

### Rationale

This requirement permits differentiated extension and format choices while preserving open interpretation, portable core access and cross-Application compatibility.

### Source

- REM-13-107
- `design-notes/13-application-and-client-compliance-model.md`, Sections 36–40

### Related Invariants

- CI-04
- CI-09
- CI-12

---

## REL-CLI-102

### Title

Justified proprietary binary formats

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

An Application **MAY** use proprietary binary formats where justified.

### Rationale

This requirement permits differentiated extension and format choices while preserving open interpretation, portable core access and cross-Application compatibility.

### Source

- REM-13-108
- `design-notes/13-application-and-client-compliance-model.md`, Sections 36–40

### Related Invariants

- CI-04
- CI-09
- CI-12

---

## REL-CLI-103

### Title

Proprietary-format disclosure

**Level:** Conformance

**Normative Keyword:** **MUST**

### Statement

When using a proprietary binary format, an Application **MUST** disclose:

1. format version;
2. whether documentation exists;
3. whether other Applications may implement it;
4. export alternatives;
5. conversion limitations; and
6. what becomes non-portable.

### Rationale

This requirement permits differentiated extension and format choices while preserving open interpretation, portable core access and cross-Application compatibility.

### Source

- REM-13-109
- `design-notes/13-application-and-client-compliance-model.md`, Sections 36–40

### Related Invariants

- CI-04
- CI-09
- CI-12

---

## REL-CLI-104

### Title

Provider preservation of associated proprietary-format Blob

**Level:** Operational

**Normative Keyword:** **MUST**

### Statement

The Provider **MUST** preserve the Blob associated with a proprietary binary format.

### Rationale

This requirement permits differentiated extension and format choices while preserving open interpretation, portable core access and cross-Application compatibility.

### Source

- REM-13-110
- `design-notes/13-application-and-client-compliance-model.md`, Sections 36–40

### Related Invariants

- CI-04
- CI-09
- CI-12

---

## REL-CLI-105

### Title

Underlying-core display when an extension is unsupported

**Level:** Operational

**Normative Keyword:** **MAY**

### Statement

If an Application cannot interpret an extension, it **MAY** still display the underlying core Record.

### Rationale

This requirement permits differentiated extension and format choices while preserving open interpretation, portable core access and cross-Application compatibility.

### Source

- REM-13-111
- `design-notes/13-application-and-client-compliance-model.md`, Sections 36–40

### Related Invariants

- CI-04
- CI-09
- CI-12

---

## REL-CLI-106

### Title

Unsupported extension must not block portable core

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An unsupported extension **MUST NOT** prevent access to the portable core unless that prevention is technically unavoidable.

### Rationale

This requirement permits differentiated extension and format choices while preserving open interpretation, portable core access and cross-Application compatibility.

### Source

- REM-13-113
- `design-notes/13-application-and-client-compliance-model.md`, Sections 36–40

### Related Invariants

- CI-04
- CI-09
- CI-12

---

## REL-CLI-107

### Title

No deliberate compatibility sabotage

**Level:** Constitutional

**Normative Keyword:** **MUST NOT**

### Statement

An Application **MUST NOT** intentionally:

1. generate malformed Records to block other Clients;
2. encrypt ordinary public Records solely to prevent interoperability;
3. change undocumented fields to break competitors;
4. misuse extensions to override core semantics; or
5. create unstable identifiers that fail outside the Application.

### Rationale

This requirement permits differentiated extension and format choices while preserving open interpretation, portable core access and cross-Application compatibility.

### Source

- REM-13-114
- `design-notes/13-application-and-client-compliance-model.md`, Sections 36–40

### Related Invariants

- CI-04
- CI-09
- CI-12

---

# 4. Non-Normative Material Accounting

- `REM-13-103`: Extension-Schema identifiers are non-normative examples remains non-normative.
- `REM-13-112`: Core-and-extension degradation example is non-normative remains non-normative.

No namespace syntax, feature taxonomy, proprietary format or degradation interface is selected by these examples.

---

# 5. Consolidation and Traceability Record

Every normative identifier in `REM-13-102–114` appears in a Source field. Both non-normative entries remain accounted for. All publication materials, intellectual-property categories, proprietary-format disclosures and sabotage prohibitions remain represented.

---

# 6. Editorial QA

- Coverage: Sections 36–40; `REM-13-102–114`.
- Numbering: `REL-CLI-097–107`, continuous after `REL-CLI-096`.
- Normative entries: 11; non-normative entries: 2.
- Proprietary implementation assets remain permitted without making canonical data secret.
- Format documentation availability is disclosed rather than universally mandated.
- Portable-core access retains the technical-unavoidability exception.
- Every requirement cites VERIFIED REM evidence and the authoritative source.

---

# Editorial Review Notes

Part 8 allows proprietary differentiation without permitting Schema secrecy or compatibility sabotage.

This part is ready for founder review and later canonical assembly.
