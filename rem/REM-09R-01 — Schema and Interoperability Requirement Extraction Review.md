# REM-09R-01 — Schema and Interoperability Requirement Extraction Review

## Document status

**Canonical requirement-extraction review**

This document reviews the completed REM-09 extraction series against the authoritative source model, `design-notes/09-schema-and-interoperability-model.md`.

The review covers all twenty-three extraction parts, Sections 1–105 and identifiers `REM-09-001` through `REM-09-432`.

The source model is authoritative. The extraction matrices do not override source wording where the two differ.

---

# 1. Review objectives

The review verifies:

1. complete source-section coverage;
2. continuous and unique requirement numbering;
3. traceability to source statements;
4. preservation of `MAY`, `SHOULD`, `MUST` and negative modal strength;
5. absence of unsupported normative promotion;
6. absence of material omission;
7. independent traceability of separately testable lists;
8. preservation of integrity, authority, compatibility, provenance, information-loss and portability qualifications;
9. preservation of non-normative examples, options and compliance fixtures;
10. preservation of unresolved questions;
11. preservation of provisional Relay v0.1 assumptions;
12. separation of Schema validity from content safety and factual truth;
13. separation of visibility, rights, permissions, provenance and Schema meaning;
14. separation of review findings from acceptable source-authored repetition.

The review does not redesign the Schema and Interoperability Model or resolve its open questions.

---

# 2. Coverage and numbering audit

| Parts | Source sections | Requirement range | Result |
|---|---:|---:|---|
| 1–4 | 1–20 | REM-09-001–076 | Covered |
| 5–8 | 21–40 | REM-09-077–157 | Covered |
| 9–12 | 41–60 | REM-09-158–225 | Covered |
| 13–16 | 61–80 | REM-09-226–293 | Covered |
| 17–20 | 81–100 | REM-09-294–368 | Covered |
| 21–23 | 101–105 | REM-09-369–432 | Covered |

## Numbering result

- 432 identifiers are present.
- The sequence is continuous from `REM-09-001` through `REM-09-432`.
- No duplicate identifier is present.
- Every entry contains **Source**, **Requirement** and **Classification**.
- All twenty-three part ranges and QA endpoints agree with the cross-file sequence.

## Section coverage result

All 105 numbered source sections are represented.

Section 105's core Schema principle is extracted. Its final editorial handoff to the Event and Synchronisation Model is correctly excluded as Schema and Interoperability programme context rather than a Model 09 requirement.

---

# 3. Review finding and completed remediation

## Finding REM-09R-F01 — Section 100 operation decomposition

The initial Part 20 extraction grouped all twenty-one Section 100 required operations under one identifier.

Each operation is independently testable, so the established review control requires separate traceability.

## Remediation

Part 20 now assigns one requirement identifier to each operation, `REM-09-347` through `REM-09-367`.

The first-reference shared-Registry limitation remains separate at `REM-09-368`. The fifteen Section 101 invariants continue at `REM-09-369` through `REM-09-383`; the Section 102 compliance scenario continues at `REM-09-384` through `REM-09-401`; and Part 23 continues without a gap at `REM-09-402`.

Part 20's decomposition and the two downstream renumberings were committed as three tightly scoped remediation changes before Part 23 was added.

## Verification

The remediated series was rechecked across all twenty-three parts:

- 432 identifiers;
- no gaps;
- no duplicate identifiers;
- no missing Source, Requirement or Classification fields;
- all twenty-one operations independently traceable;
- all downstream references and QA ranges consistent.

No remaining remediation is required.

---

# 4. Overall assessment

REM-09 is structurally complete and substantively faithful across all 432 entries.

The review confirmed correct treatment of:

- Schema purpose, scope, definitions and anti-ownership boundaries;
- namespaced identifiers, versioning and compatibility declarations;
- signed, integrity-addressed, immutable Schema definitions;
- Schema Publisher authority and disappearance;
- core, Application and community Schema Namespaces;
- strict core fields, extension containers and unknown-field preservation;
- protocol, Provider and Application validation layers;
- support levels, discovery, negotiation and safe fallback;
- deprecation, migration and cross-Schema translation;
- provenance, loss disclosure and canonical-versus-derived results;
- Interoperability Profiles and compatibility claims;
- encryption, specialised Blobs and executable Records;
- permissions, visibility, rights, provenance, localisation and accessibility;
- deletion, historical versions and Record transfer;
- fixtures, round-trip preservation and interoperability-failure detection;
- Schema conflicts, aliases, forks and core amendment;
- all twenty-one Section 100 required operations;
- all fifteen Section 101 invariants;
- the complete Section 102 compliance scenario;
- all unresolved and deferred design items;
- all eighteen Section 104 provisional assumptions; and
- the final cooperation-without-lock-in principle.

Following the completed Section 100 remediation, no defect remains that blocks Requirements Catalogue generation.

---

# 5. Normative-strength audit

## 5.1 Explicit source modals

The audit compared source-attributed `MUST`, `SHOULD`, `MAY` and negative forms with the extracted requirement text.

No explicit source `MUST`, `MUST NOT`, `SHOULD`, `SHOULD NOT` or `MAY` was materially weakened, strengthened or reversed.

## 5.2 Declarative protocol behaviours

Declarative source statements were rendered as testable requirements only where they define protocol behaviour or a semantic boundary.

Reviewed examples include:

- `REM-09-004`: a Schema defines a Record's structure and meaning without owning the Record;
- `REM-09-045`: a published Schema version is not silently rewritten;
- `REM-09-134`: Schema support is declared using defined support levels;
- `REM-09-267`: translation output is not presented as the original Record;
- `REM-09-375`: Publisher disappearance does not make Records non-portable; and
- `REM-09-432`: shared meaning enables cooperation without Application lock-in.

These preserve source-defined semantics without inventing a Schema language, registry topology, governance body or licensing rule.

## 5.3 Compliance scenario strength

The Section 102 preamble says a basic implementation “should” pass the scenario.

The extracted scenario behaviours therefore remain `SHOULD` requirements. Named Applications, Providers and Schema Identifiers remain explicitly non-normative test fixtures.

## 5.4 Provisional-source treatment

Section 104 is explicitly provisional.

Its eighteen assumptions remain marked **Provisional v0.1 Decision** and are not promoted into settled protocol obligations by the extraction or this review.

---

# 6. Qualification and boundary audit

## 6.1 Schema authority and Record ownership

Schema Publishers define and publish Schema meaning but do not own Records created using those Schemas.

Provider storage, Registry ranking, Application support and Schema publication remain distinct from Record control and identity authority.

## 6.2 Integrity, availability and historical validity

Integrity addressing and signatures support verification but do not make content safe or true.

Published versions remain immutable, historical Records retain their applicable Schema context, and Publisher disappearance does not erase portability or verifiability.

Registry mirrors, export-bundled copies and content-addressed copies remain availability mechanisms rather than new authority sources.

## 6.3 Compatibility and translation

Compatibility declarations, aliases and Translation Profiles do not imply lossless conversion unless that property is established.

Translation retains provenance and loss disclosure. Unsupported Records are not silently converted, and lossy migration remains approval-gated where the source requires it.

## 6.4 Permission, visibility and rights separation

Schema access permissions do not automatically extend to unrelated Schemas.

Visibility and usage rights remain separate. Schema-defined visibility constraints, rights vocabularies and repository policy retain their own scopes.

## 6.5 Unknown content and executable behaviour

Unknown but structurally valid Schemas, Records, extensions and Blobs remain preservable without being interpreted or executed.

Schema validity does not authorise execution, establish factual truth or guarantee content safety.

---

# 7. Non-normative, unresolved and provisional audit

## 7.1 Non-normative material

Seventy-one entries are explicitly marked as non-normative examples, options, considerations, contexts or test fixtures.

Illustrative identifiers, JSON fragments, field names, namespace strings, profile names, UI messages, support tables and scenario actors do not create unsupported conformance obligations.

## 7.2 Open and deferred questions

Fifteen unresolved or deferred entries remain explicit:

- exact Schema Identifier syntax at `REM-09-016`;
- final Schema language at `REM-09-056`;
- exact portable rich-text representation at `REM-09-183`; and
- all twelve Section 103 questions at `REM-09-402` through `REM-09-413`.

The later Section 103 questions repeat the source's continuing uncertainty about Schema language and rich text. This source-authored reinforcement does not resolve either question.

No Schema language, canonical storage combination, namespace-proof mechanism, core-governance body, unknown-field rule, inheritance model, rich-text format, Translation Profile signing system, advisory authority, executable-Record policy, minimum profile set or licence is invented.

## 7.3 Provisional v0.1 decisions

All eighteen Section 104 assumptions remain explicitly marked **Provisional v0.1 Decision** at `REM-09-414` through `REM-09-431`.

The exact Schema Identifier syntax also remains a **Provisional Design Boundary** at `REM-09-016`, not a settled syntax choice.

---

# 8. Required-operation and invariant audit

## Schema operations

All twenty-one Section 100 operations are independently traceable at `REM-09-347` through `REM-09-367`, covering:

- Schema resolution, retrieval, integrity verification and Publisher verification;
- Record-structure and Schema-constraint validation;
- preservation of unknown Schemas and extensions;
- support-level listing and declaration;
- Application Schema, revision and major-version publication;
- deprecation and compatibility declarations;
- explicit-profile translation and translation provenance;
- Schema-reference export and import;
- conflicting-definition detection; and
- Schema conformance fixtures.

The shared automated Registry may remain limited in the first reference implementation at `REM-09-368`; that limitation does not weaken the operation requirements.

## Schema invariants

All fifteen Section 101 invariants are present at `REM-09-369` through `REM-09-383`.

They preserve Schema/Record ownership separation, published-version immutability, historical validity, unknown-content preservation, major-version semantics, non-destructive deprecation, portability after Publisher disappearance, translation provenance, non-authoritative Registry ranking, non-silent conversion, safety-and-truth boundaries, minimal core scope and namespace non-reassignment.

---

# 9. Omission and duplication audit

No missing numbered source section or material conceptual omission remains.

No duplicate identifier or contradictory duplicate obligation is present.

The exact requirement text “A published Schema version MUST NOT be silently rewritten” appears at both `REM-09-045` and the later Section 101 invariant `REM-09-370`. This is source-authored reinforcement with distinct source traceability, not a contradictory extraction defect. Later catalogue generation may consolidate equivalent obligations while preserving both REM references.

Other repeated concepts across operational sections, invariants, the compliance scenario, open questions and provisional decisions likewise retain their separate source locations.

---

# 10. Terminology audit

Schema, Schema Identifier, Schema Namespace, Schema Publisher, Schema Registry, Translation Profile, Interoperability Profile, compatibility declaration, extension container, Record, Blob, Application, Provider and provenance are used consistently.

Schema meaning remains distinct from Record ownership, Provider custody, Registry preference, Application support, content safety, factual truth, visibility, rights and permission.

No terminology inconsistency blocks catalogue generation.

---

# 11. Final review verdict

## Verdict: **Verified after remediation — ready for Requirements Catalogue generation**

REM-09 completely covers the authoritative Schema and Interoperability Model, is continuously numbered, preserves normative strength and qualifications, independently traces the Section 100 operations, and keeps non-normative, unresolved and provisional material visibly distinct.

The Section 100 decomposition finding has been fully remediated and reverified. No blocking omission, normative-status defect, identifier defect or material ambiguity remains.

The next approved editorial step is generation of the Schema and Interoperability Requirements Catalogue from the reviewed REM-09 series.

---

# 12. Final editorial QA

This review has been checked for:

- all twenty-three REM-09 parts and all 105 source sections;
- continuous range `REM-09-001` through `REM-09-432`;
- completed Section 100 operation decomposition;
- evidence-based modal-strength analysis;
- complete operation and invariant coverage;
- preservation of authority, integrity, compatibility, provenance and portability qualifications;
- preservation of fifteen unresolved or deferred entries;
- preservation of eighteen provisional v0.1 decisions and one provisional design boundary;
- preservation of seventy-one non-normative entries;
- absence of invented resolutions; and
- a clear post-remediation catalogue-readiness verdict.
