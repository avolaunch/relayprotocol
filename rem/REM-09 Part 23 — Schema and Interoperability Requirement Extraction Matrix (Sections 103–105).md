# REM-09 Part 23 — Schema and Interoperability Requirement Extraction Matrix (Sections 103–105)

## Document status

**Canonical editorial extraction**

This document extracts the open design questions, provisional v0.1 decisions and core principle from Sections 103–105 of `design-notes/09-schema-and-interoperability-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-09 sequence from `REM-09-401`.

---

## Extraction scope

This part covers all twelve Section 103 open design questions, all eighteen Section 104 provisional v0.1 assumptions and the Section 105 core Schema principle. The contextual handoff to the Event and Synchronisation Model is excluded.

Requirement identifiers continue at `REM-09-402`.

---

## REM-09-402 — Schema language

**Source**  
Section 103.1 asks whether Relay should use JSON Schema, a restricted JSON Schema profile, CDDL, a custom schema language or another format.

**Requirement**  
**Open Design Question:** Which Schema language or profile SHOULD Relay use?

**Classification**  
Open design question; Schema language; format selection.

---

## REM-09-403 — Canonical Schema storage

**Source**  
Section 103.2 asks whether Schema definitions should be Registry-hosted, Publisher-hosted, content-addressed, bundled in exports or all of the above.

**Requirement**  
**Open Design Question:** Where and by which combination of mechanisms SHOULD canonical Schema definitions be stored and distributed?

**Classification**  
Open design question; canonical Schema storage; distribution.

---

## REM-09-404 — Schema Namespace verification

**Source**  
Section 103.3 asks what mechanism proves control over a Schema Namespace.

**Requirement**  
**Open Design Question:** What mechanism SHOULD prove control over a Schema Namespace?

**Classification**  
Open design question; Schema Namespace; control verification.

---

## REM-09-405 — Core Schema governance

**Source**  
Section 103.4 asks which organisation or process controls the `com.relay` namespace.

**Requirement**  
**Open Design Question:** Which organisation or governance process SHOULD control the `com.relay` Schema Namespace?

**Classification**  
Open design question; core Schema; namespace governance.

---

## REM-09-406 — Unknown-field placement

**Source**  
Section 103.5 asks whether unknown fields should be allowed anywhere or only inside extension containers.

**Requirement**  
**Open Design Question:** SHOULD unknown fields be permitted anywhere in a Record, or only inside extension containers?

**Classification**  
Open design question; unknown fields; extension container.

---

## REM-09-407 — Schema inheritance

**Source**  
Section 103.6 asks whether v0.1 should support inheritance or prefer composition only.

**Requirement**  
**Open Design Question:** SHOULD Relay v0.1 support Schema inheritance, or SHOULD it prefer composition only?

**Classification**  
Open design question; inheritance; composition.

---

## REM-09-408 — Portable rich text

**Source**  
Section 103.7 asks what portable rich-text representation core publishing Schemas should use.

**Requirement**  
**Open Design Question:** Which portable rich-text representation SHOULD core publishing Schemas use?

**Classification**  
Open design question; rich text; core publishing Schema.

---

## REM-09-409 — Translation Profile publication and signing

**Source**  
Section 103.8 asks how translation tools should publish and sign mappings.

**Requirement**  
**Open Design Question:** How SHOULD translation tools publish and sign Translation Profile mappings?

**Classification**  
Open design question; Translation Profile; publication and signing.

---

## REM-09-410 — Authoritative Schema security advisories

**Source**  
Section 103.9 asks who may issue authoritative Schema security warnings.

**Requirement**  
**Open Design Question:** Who MAY issue authoritative Schema security warnings?

**Classification**  
Open design question; Schema security; advisory authority.

---

## REM-09-411 — Executable Records in v0.1

**Source**  
Section 103.10 asks whether executable or automation Schemas should be permitted in v0.1.

**Requirement**  
**Open Design Question:** SHOULD executable or automation Schemas be permitted in Relay v0.1?

**Classification**  
Open design question; executable Record; v0.1 scope.

---

## REM-09-412 — Minimum Interoperability Profiles

**Source**  
Section 103.11 asks which minimum profiles the first reference implementation should support.

**Requirement**  
**Open Design Question:** Which minimum Interoperability Profiles SHOULD the first reference implementation support?

**Classification**  
Open design question; Interoperability Profile; reference implementation.

---

## REM-09-413 — Schema rights and licensing

**Source**  
Section 103.12 asks what licence should apply to core Schemas and Registry metadata.

**Requirement**  
**Open Design Question:** Which licence SHOULD apply to core Schemas and Schema Registry metadata?

**Classification**  
Open design question; Schema rights; licensing.

---

## REM-09-414 — JSON-compatible Schema-based Records

**Source**  
Section 104 provisionally assumes Schema-based JSON-compatible Records.

**Requirement**  
**Provisional v0.1 Decision:** Relay v0.1 provisionally assumes Schema-based, JSON-compatible Records.

**Classification**  
Provisional v0.1 decision; Record representation; JSON compatibility.

---

## REM-09-415 — Globally unique namespaced Schema Identifiers

**Source**  
Section 104 provisionally assumes globally unique namespaced Schema Identifiers.

**Requirement**  
**Provisional v0.1 Decision:** Relay v0.1 provisionally assumes globally unique, namespaced Schema Identifiers.

**Classification**  
Provisional v0.1 decision; Schema Identifier; global uniqueness.

---

## REM-09-416 — Explicit major Schema versions

**Source**  
Section 104 provisionally assumes explicit major Schema versions.

**Requirement**  
**Provisional v0.1 Decision:** Relay v0.1 provisionally assumes explicit major Schema versions.

**Classification**  
Provisional v0.1 decision; Schema versioning; major version.

---

## REM-09-417 — Signed integrity-addressed Schema definitions

**Source**  
Section 104 provisionally assumes signed, integrity-addressed Schema definitions.

**Requirement**  
**Provisional v0.1 Decision:** Relay v0.1 provisionally assumes signed, integrity-addressed Schema definitions.

**Classification**  
Provisional v0.1 decision; Schema integrity; signature.

---

## REM-09-418 — Immutable published Schema revisions

**Source**  
Section 104 provisionally assumes immutable published Schema revisions.

**Requirement**  
**Provisional v0.1 Decision:** Relay v0.1 provisionally assumes immutable published Schema revisions.

**Classification**  
Provisional v0.1 decision; published revision; immutability.

---

## REM-09-419 — Small Relay core namespace

**Source**  
Section 104 provisionally assumes a small Relay core namespace.

**Requirement**  
**Provisional v0.1 Decision:** Relay v0.1 provisionally assumes a small Relay core Schema Namespace.

**Classification**  
Provisional v0.1 decision; core namespace; minimal scope.

---

## REM-09-420 — Open Application-defined namespaces

**Source**  
Section 104 provisionally assumes open Application-defined namespaces.

**Requirement**  
**Provisional v0.1 Decision:** Relay v0.1 provisionally assumes open Application-defined Schema Namespaces.

**Classification**  
Provisional v0.1 decision; Application namespace; extensibility.

---

## REM-09-421 — Strict core fields and namespaced extensions

**Source**  
Section 104 provisionally assumes strict core fields with namespaced extension containers.

**Requirement**  
**Provisional v0.1 Decision:** Relay v0.1 provisionally assumes strict core fields with namespaced extension containers.

**Classification**  
Provisional v0.1 decision; core fields; extension container.

---

## REM-09-422 — Deterministic protocol-level validation

**Source**  
Section 104 provisionally assumes deterministic protocol-level validation.

**Requirement**  
**Provisional v0.1 Decision:** Relay v0.1 provisionally assumes deterministic protocol-level Schema validation.

**Classification**  
Provisional v0.1 decision; validation; determinism.

---

## REM-09-423 — Unknown Schema and extension preservation

**Source**  
Section 104 provisionally assumes preservation of unknown Schemas and extensions.

**Requirement**  
**Provisional v0.1 Decision:** Relay v0.1 provisionally assumes preservation of unknown Schemas and extensions.

**Classification**  
Provisional v0.1 decision; unknown Schema; extension preservation.

---

## REM-09-424 — Explicit support levels

**Source**  
Section 104 provisionally assumes explicit Application and Provider support levels.

**Requirement**  
**Provisional v0.1 Decision:** Relay v0.1 provisionally assumes explicit Application and Provider Schema support levels.

**Classification**  
Provisional v0.1 decision; support level; Application and Provider.

---

## REM-09-425 — Optional translation with provenance

**Source**  
Section 104 provisionally assumes optional Schema translation with provenance.

**Requirement**  
**Provisional v0.1 Decision:** Relay v0.1 provisionally assumes optional Schema translation with provenance.

**Classification**  
Provisional v0.1 decision; Schema translation; provenance.

---

## REM-09-426 — No silent lossy conversion

**Source**  
Section 104 provisionally assumes no silent lossy conversion.

**Requirement**  
**Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that lossy conversion is never silent.

**Classification**  
Provisional v0.1 decision; lossy conversion; disclosure.

---

## REM-09-427 — Deprecation without invalidation

**Source**  
Section 104 provisionally assumes deprecation without invalidation.

**Requirement**  
**Provisional v0.1 Decision:** Relay v0.1 provisionally assumes Schema deprecation without Record invalidation.

**Classification**  
Provisional v0.1 decision; Schema deprecation; Record validity.

---

## REM-09-428 — Registry mirrors and export-bundled copies

**Source**  
Section 104 provisionally assumes Registry mirrors and export-bundled Schema copies.

**Requirement**  
**Provisional v0.1 Decision:** Relay v0.1 provisionally assumes Schema Registry mirrors and export-bundled Schema copies.

**Classification**  
Provisional v0.1 decision; Registry mirror; export portability.

---

## REM-09-429 — Composition over unrestricted inheritance

**Source**  
Section 104 provisionally assumes composition is preferred over unrestricted inheritance.

**Requirement**  
**Provisional v0.1 Decision:** Relay v0.1 provisionally prefers Schema composition over unrestricted inheritance.

**Classification**  
Provisional v0.1 decision; composition; inheritance constraint.

---

## REM-09-430 — No universal Application support requirement

**Source**  
Section 104 provisionally assumes no requirement that every Application support every Schema.

**Requirement**  
**Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that an Application need not support every Schema.

**Classification**  
Provisional v0.1 decision; Application support; Schema diversity.

---

## REM-09-431 — Profiles describe meaningful support groups

**Source**  
Section 104 provisionally assumes Interoperability Profiles describe meaningful groups of supported Schemas.

**Requirement**  
**Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that Interoperability Profiles describe meaningful groups of supported Schemas.

**Classification**  
Provisional v0.1 decision; Interoperability Profile; support grouping.

---

## REM-09-432 — Cooperation without Application lock-in

**Source**  
Section 105 reduces the Schema and Interoperability Model to one core rule: Relay standardises enough meaning for Applications to cooperate while preserving freedom to invent new Record types without trapping the user inside the originating Application.

**Requirement**  
Relay MUST standardise enough shared meaning for Applications to cooperate and MUST NOT allow a new Record type to trap the user inside the Application that invented it.

**Classification**  
Core Schema principle; interoperability; anti-lock-in.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 103–105.
- All twelve open design questions and all eighteen provisional v0.1 assumptions are represented individually.
- The Section 105 contextual handoff is excluded as non-requirement programme context.

## Numbering verification

- Previous endpoint: `REM-09-401`.
- Current range: `REM-09-402` through `REM-09-432`.
- Thirty-one identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- Each open question remains traceable to its numbered Section 103 subsection.
- Each provisional assumption remains independently traceable to Section 104.

## Normative-language verification

- Open questions remain unresolved and do not select an outcome.
- Section 104 statements remain explicitly provisional and are not promoted into settled protocol requirements.
- The core principle preserves both cooperation and anti-lock-in force.

## Provisional and unresolved verification

- Twelve entries are marked **Open Design Question**.
- Eighteen entries are marked **Provisional v0.1 Decision**.
- No Schema language, storage topology, governance body, licence or executable-Record policy is silently selected.

## Editorial verification

- The core principle does not require a universal Schema or universal Application support.
- Application-defined Record types remain permitted without creating Application ownership or user lock-in.
- No Event and Synchronisation requirement is introduced from the closing handoff sentence.
