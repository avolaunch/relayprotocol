# EA-05-09 — Schema and Interoperability Requirements Catalogue

## Part 23 — Open Questions, Provisional Decisions and Core Principle

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Schema and Interoperability  
**Status:** Founder Review Draft

---

# 1. Purpose

This part closes the Schema and Interoperability source by preserving unresolved questions and provisional assumptions without promoting them into settled catalogue requirements, and by carrying forward the normative core principle.

The authoritative design source remains `design-notes/09-schema-and-interoperability-model.md`.

---

# 2. Scope

This part covers Sections 103–105 and `REM-09-402–432`. The contextual handoff to the Event and Synchronisation Model is excluded.

---

# 3. Normative Requirement

---

## REL-SCH-315

### Title

Cooperation without Application Lock-In

**Level:** Constitutional

**Normative Keyword:** **MUST / MUST NOT**

### Statement

Relay **MUST** standardise enough shared meaning for Applications to cooperate and **MUST NOT** allow a new Record type to trap the user inside the Application that invented it.

### Rationale

Shared meaning must enable cooperation without turning application-defined formats into Application ownership or user lock-in.

### Source

- REM-09-432
- `design-notes/09-schema-and-interoperability-model.md`, Section 105

### Related Invariants

- CI-04
- CI-09
- CI-10

---

# 4. Open Design Questions

The following entries remain unresolved and receive no ordinary `REL-SCH` identifier:

- `REM-09-402`: Schema language or profile.
- `REM-09-403`: canonical Schema storage and distribution.
- `REM-09-404`: Schema Namespace control verification.
- `REM-09-405`: governance of the `com.relay` Schema Namespace.
- `REM-09-406`: placement of unknown fields.
- `REM-09-407`: inheritance versus composition in v0.1.
- `REM-09-408`: portable rich-text representation.
- `REM-09-409`: Translation Profile publication and signing.
- `REM-09-410`: authority for Schema security advisories.
- `REM-09-411`: executable or automation Schemas in v0.1.
- `REM-09-412`: minimum first-reference Interoperability Profiles.
- `REM-09-413`: licensing for core Schemas and Registry metadata.

No outcome is selected by this catalogue.

---

# 5. Provisional v0.1 Decisions

The following Section 104 assumptions remain explicitly provisional and receive no ordinary `REL-SCH` identifier:

- `REM-09-414`: Schema-based, JSON-compatible Records.
- `REM-09-415`: globally unique namespaced Schema Identifiers.
- `REM-09-416`: explicit major Schema versions.
- `REM-09-417`: signed, integrity-addressed Schema definitions.
- `REM-09-418`: immutable published Schema revisions.
- `REM-09-419`: a small Relay core Schema Namespace.
- `REM-09-420`: open Application-defined Schema Namespaces.
- `REM-09-421`: strict core fields with namespaced extension containers.
- `REM-09-422`: deterministic protocol-level Schema validation.
- `REM-09-423`: preservation of unknown Schemas and extensions.
- `REM-09-424`: explicit Application and Provider support levels.
- `REM-09-425`: optional Schema translation with provenance.
- `REM-09-426`: no silent lossy conversion.
- `REM-09-427`: Schema deprecation without Record invalidation.
- `REM-09-428`: Registry mirrors and export-bundled Schema copies.
- `REM-09-429`: composition preferred over unrestricted inheritance.
- `REM-09-430`: no universal Application Schema-support requirement.
- `REM-09-431`: Interoperability Profiles for meaningful support groups.

These entries are recorded for traceability but are not promoted into settled normative requirements.

---

# 6. Consolidation and Traceability Record

All twelve open questions, all eighteen provisional decisions and the Section 105 core principle in `REM-09-402–432` are accounted for. Only the explicitly normative core principle receives an ordinary catalogue identifier.

---

# 7. Editorial QA

- Coverage: Sections 103–105; `REM-09-402–432`.
- Numbering: `REL-SCH-315`, continuous after `REL-SCH-314`.
- Twelve open questions remain unresolved.
- Eighteen v0.1 assumptions remain explicitly provisional.
- No Schema language, storage topology, namespace proof, governance body, rich-text format, licence or executable-Record policy is selected.
- The core principle retains both **MUST** cooperation and **MUST NOT** lock-in force.
- The Event and Synchronisation handoff introduces no Schema requirement.
- Traceability accounts for every REM entry without manufacturing normative force.

---

# Editorial Review Notes

Part 23 closes the catalogue source at `REM-09-432` while preserving the editorial distinction between settled requirements, unresolved questions and provisional assumptions.

This part is ready for founder review and later assembly into the eventual `EA-05-09 — Schema and Interoperability Requirements Catalogue v1.0`.
