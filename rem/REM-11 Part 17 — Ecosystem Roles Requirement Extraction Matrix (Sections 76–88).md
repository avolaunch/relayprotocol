# REM-11 Part 17 — Ecosystem Roles Requirement Extraction Matrix (Sections 76–88)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 76–88 of `design-notes/11-ecosystem-roles.md`.

The authoritative design source remains the sole normative source. This part continues the REM-11 sequence from `REM-11-295` and completes the initial REM-11 extraction.

---

## Extraction scope

This part covers open design questions, provisional v0.1 role decisions, the core ecosystem principle and the editorial handoff.

Requirement identifiers continue at `REM-11-296`.

---

## REM-11-296 — Role identity format

**Source**  
Section 76 asks which identity form ecosystem actors should use.

**Requirement**  
**Open Design Question:** Should Providers, Applications, Resolvers and other actors use specialised Relay Identifier types, ordinary Relay Identities with role Manifests, existing organisational identifiers or a combination?

**Classification**  
Open design question; role identity; unresolved decision.

---

## REM-11-297 — Role manifest format

**Source**  
Section 77 asks whether service roles should share a common Manifest format.

**Requirement**  
**Open Design Question:** Should all service roles use one common Manifest format with role-specific extensions?

**Classification**  
Open design question; role manifest; unresolved decision.

---

## REM-11-298 — Combined-role enforcement

**Source**  
Section 78 asks which forms should enforce role separation.

**Requirement**  
**Open Design Question:** Which role separations should be architectural, cryptographic, contractual, auditable or organisational?

**Classification**  
Open design question; combined roles; unresolved enforcement.

---

## REM-11-299 — Governance Body structure

**Source**  
Section 79 asks which governance model prevents major commercial-service control of the protocol.

**Requirement**  
**Open Design Question:** What governance model best prevents the commercial operator of a major Relay service from controlling the protocol?

**Classification**  
Open design question; governance; unresolved structure.

---

## REM-11-300 — Service certification

**Source**  
Section 80 asks which roles should require formal conformance testing before compatibility claims.

**Requirement**  
**Open Design Question:** Which roles should require formal conformance testing before using Relay compatibility claims, including whether Providers, Resolvers, Migration Services, Authorisation Services or Independent Verifiers should be candidates?

**Classification**  
Open design question; certification; unresolved roles.

---

## REM-11-301 — AI Service identity

**Source**  
Section 81 asks whether external model Providers should be directly declared actors.

**Requirement**  
**Open Design Question:** Should external model Providers appear as directly declared Relay actors even where the user interacts only with the primary Application?

**Classification**  
Open design question; AI Service; actor identity.

---

## REM-11-302 — Sub-processor visibility

**Source**  
Section 82 asks how much infrastructure dependency detail users should see.

**Requirement**  
**Open Design Question:** How much detail should users see about infrastructure subcontractors and service dependencies?

**Classification**  
Open design question; sub-processors; visibility.

---

## REM-11-303 — Role-specific legal responsibility

**Source**  
Section 83 asks how protocol roles should map to legal roles and warns against implying one universal classification.

**Requirement**  
**Open Design Question:** How should Relay roles map to legal roles such as data controller, data processor, joint controller, custodian or publisher, without falsely implying one universal legal classification?

**Classification**  
Open design question; legal responsibility; terminology boundary.

---

## REM-11-304 — Role reputation

**Source**  
Section 84 asks whether Relay should define service-performance Records or leave reputation external.

**Requirement**  
**Open Design Question:** Should Relay define standard service-performance Records or leave all reputation systems external?

**Classification**  
Open design question; role reputation; unresolved standardisation.

---

## REM-11-305 — Recovery Authority safeguards

**Source**  
Section 85 asks which Recovery Authority combinations balance usability and decentralisation.

**Requirement**  
**Open Design Question:** Which Recovery Authority combinations provide usability without creating a new central identity gatekeeper?

**Classification**  
Open design question; Recovery Authority; safeguards.

---

## REM-11-306 — Service exit

**Source**  
Section 86 asks which minimum exit and migration behaviour each role should support.

**Requirement**  
**Open Design Question:** What minimum exit and migration behaviour should each service role support?

**Classification**  
Open design question; service exit; migration.

---

## REM-11-307 — Multi-role organisation assumption

**Source**  
Section 87 provisionally assumes that one organisation may perform several roles.

**Requirement**  
**Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that one organisation may perform several roles.

**Classification**  
Provisional v0.1 decision; combined roles; not settled permanent design.

---

## REM-11-308 — Separate role declaration assumption

**Source**  
Section 87 provisionally assumes that each role remains separately declared.

**Requirement**  
**Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that each role remains separately declared.

**Classification**  
Provisional v0.1 decision; role declaration; not settled permanent design.

---

## REM-11-309 — Role-bound and purpose-bound authority assumption

**Source**  
Section 87 provisionally assumes that authority is role-bound and purpose-bound.

**Requirement**  
**Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that authority is role-bound and purpose-bound.

**Classification**  
Provisional v0.1 decision; authority scope; not settled permanent design.

---

## REM-11-310 — Stable Application identity and Manifest assumption

**Source**  
Section 87 provisionally assumes stable Application Identity and Manifest requirements.

**Requirement**  
**Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that every Application has a stable Application Identity and Manifest.

**Classification**  
Provisional v0.1 decision; Application identity; not settled permanent design.

---

## REM-11-311 — Replaceable Provider assumption

**Source**  
Section 87 provisionally assumes that Providers remain replaceable.

**Requirement**  
**Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that Providers remain replaceable.

**Classification**  
Provisional v0.1 decision; Provider replacement; not settled permanent design.

---

## REM-11-312 — Designated Repository Service assumption

**Source**  
Section 87 provisionally assumes that Repository Services operate canonical state only while designated.

**Requirement**  
**Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that Repository Services operate canonical state only while designated.

**Classification**  
Provisional v0.1 decision; Repository Service; not settled permanent design.

---

## REM-11-313 — Verifiable Resolver-result assumption

**Source**  
Section 87 provisionally assumes that Resolvers return independently verifiable results.

**Requirement**  
**Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that Resolvers return independently verifiable results.

**Classification**  
Provisional v0.1 decision; Resolver; not settled permanent design.

---

## REM-11-314 — Derived Indexer and Feed views assumption

**Source**  
Section 87 provisionally assumes that Indexers and Feed Generators produce derived views.

**Requirement**  
**Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that Indexers and Feed Generators produce derived views.

**Classification**  
Provisional v0.1 decision; derived views; not settled permanent design.

---

## REM-11-315 — Non-canonical Mirror and Backup assumption

**Source**  
Section 87 provisionally assumes that Mirrors and Backups are non-canonical.

**Requirement**  
**Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that Mirrors and Backups are non-canonical.

**Classification**  
Provisional v0.1 decision; Mirrors and Backups; not settled permanent design.

---

## REM-11-316 — Controller-authorised Migration Service assumption

**Source**  
Section 87 provisionally assumes that Migration Services require explicit Controller authority.

**Requirement**  
**Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that Migration Services require explicit Controller authority.

**Classification**  
Provisional v0.1 decision; Migration Service; not settled permanent design.

---

## REM-11-317 — Recovery and ordinary access separation assumption

**Source**  
Section 87 provisionally assumes that Recovery Authorities remain distinct from ordinary Application access.

**Requirement**  
**Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that Recovery Authorities are distinct from ordinary Application access.

**Classification**  
Provisional v0.1 decision; Recovery Authority; not settled permanent design.

---

## REM-11-318 — Schema Publisher ownership boundary assumption

**Source**  
Section 87 provisionally assumes that Schema Publishers do not own user Records.

**Requirement**  
**Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that Schema Publishers do not own user Records.

**Classification**  
Provisional v0.1 decision; Schema Publisher; not settled permanent design.

---

## REM-11-319 — Verifier and Witness authority boundary assumption

**Source**  
Section 87 provisionally assumes that Independent Verifiers and Witnesses do not become canonical authorities.

**Requirement**  
**Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that Independent Verifiers and Witnesses do not become canonical authorities.

**Classification**  
Provisional v0.1 decision; verification roles; not settled permanent design.

---

## REM-11-320 — Credential-role separation assumption

**Source**  
Section 87 provisionally assumes separation of Credential Issuer, Holder and Verifier roles.

**Requirement**  
**Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that Credential Issuers, Holders and Verifiers remain separate.

**Classification**  
Provisional v0.1 decision; Credential roles; not settled permanent design.

---

## REM-11-321 — AI activity separation assumption

**Source**  
Section 87 provisionally assumes that AI Services distinguish named processing activities.

**Requirement**  
**Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that AI Services distinguish inference, training, embeddings, evaluation and related activities.

**Classification**  
Provisional v0.1 decision; AI activities; not settled permanent design.

---

## REM-11-322 — First-party Application parity assumption

**Source**  
Section 87 provisionally assumes equal Permission rules for first- and third-party Applications.

**Requirement**  
**Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that first-party Applications remain subject to the same Permission rules as third-party Applications.

**Classification**  
Provisional v0.1 decision; Application parity; not settled permanent design.

---

## REM-11-323 — Cross-role data-use disclosure assumption

**Source**  
Section 87 provisionally assumes disclosure of cross-role data use.

**Requirement**  
**Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that combined-role organisations disclose cross-role data use.

**Classification**  
Provisional v0.1 decision; combined-role disclosure; not settled permanent design.

---

## REM-11-324 — Non-global-Provider Governance Body assumption

**Source**  
Section 87 provisionally assumes that the Governance Body is not the mandatory global Provider.

**Requirement**  
**Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that the Governance Body does not operate as the mandatory global Provider.

**Classification**  
Provisional v0.1 decision; Governance Body; not settled permanent design.

---

## REM-11-325 — Subsequent compliance-requirement assumption

**Source**  
Section 87 provisionally assumes later definition of role-specific compliance requirements.

**Requirement**  
**Provisional v0.1 Decision:** Relay v0.1 provisionally assumes that role-specific compliance requirements will be defined in subsequent protocol sections.

**Classification**  
Provisional v0.1 decision; compliance requirements; not settled permanent design.

---

## REM-11-326 — Core ecosystem authority principle

**Source**  
Section 88 reduces the Ecosystem Roles Model to explicit role authority and protection of digital continuity.

**Requirement**  
In Relay, authority **MUST** belong only to the role explicitly granted to an actor, and a company **MUST NOT** gain control over a person's digital continuity merely by performing several useful services around it.

**Classification**  
Core ecosystem principle; explicit role authority; digital continuity.

---

## REM-11-327 — Provider Compliance Model handoff is non-normative

**Source**  
Section 88 identifies the next core object and its subject.

**Requirement**  
**Non-normative Editorial Handoff:** the next core object is the Relay Provider Compliance Model, covering the minimum technical, operational and portability obligations for Relay-compatible Provider claims.

**Classification**  
Non-normative; editorial handoff; next model.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 76–88 and reaches the end of the authoritative design note.
- All eleven open questions remain unresolved.
- All nineteen provisional decisions remain explicitly provisional.
- The Provider Compliance Model handoff remains non-normative.
- No role-Identifier format, Manifest format, enforcement model, governance structure, certification regime, legal mapping, reputation system or exit minimum is selected.

## Numbering verification

- Previous endpoint: `REM-11-295`.
- Current range: `REM-11-296` through `REM-11-327`.
- Thirty-two identifiers are continuous, unique and source ordered.
- Full initial extraction range: `REM-11-001` through `REM-11-327`.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- Each open question and provisional decision remains independently traceable.
- The core principle retains both explicit-role authority and anti-control effects.

## Normative-language verification

- Open questions generate no ordinary settled requirement.
- Provisional assumptions are not presented as permanent design.
- The core principle retains **MUST** role-bound authority and **MUST NOT** company control over digital continuity.
- The next-model description creates no Ecosystem Roles obligation.

## Non-normative verification

- Candidate roles, structures, enforcement modes and legal classifications remain open options.
- The handoff to Provider Compliance remains editorial context only.

## Editorial verification

- Legal-role terminology does not imply one universal classification.
- First- and third-party Application parity remains provisional rather than silently settled.
- Subsequent compliance requirements remain deferred to later protocol sections.
