# REM-08R-01 — Discovery and Resolution Requirement Extraction Review

## Document status

**Canonical requirement-extraction review**

This document reviews the completed REM-08 extraction series against the authoritative source model, `design-notes/08-discovery-and-resolution-model.md`.

The review covers all eighteen extraction parts, Sections 1–89 and identifiers `REM-08-001` through `REM-08-536`.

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
8. preservation of authority, freshness, timing, privacy and availability qualifications;
9. preservation of non-normative examples, options and compliance fixtures;
10. preservation of unresolved questions;
11. preservation of provisional Relay v0.1 decisions;
12. separation of discovery, resolution, moderation, blocking and interaction permission;
13. separation of identifier continuity from current Handle, Provider, Service URL or application;
14. separation of review findings from acceptable editorial explanation.

The review does not redesign the Discovery and Resolution Model or resolve its open questions.

---

# 2. Coverage and numbering audit

| Parts | Source sections | Requirement range | Result |
|---|---:|---:|---|
| 1–4 | 1–20 | REM-08-001–144 | Covered |
| 5–8 | 21–40 | REM-08-145–264 | Covered |
| 9–12 | 41–60 | REM-08-265–356 | Covered |
| 13–16 | 61–80 | REM-08-357–447 | Covered |
| 17–18 | 81–89 | REM-08-448–536 | Covered |

## Numbering result

- 536 identifiers are present.
- The sequence is continuous from `REM-08-001` through `REM-08-536`.
- No duplicate identifier is present.
- Every entry contains **Source**, **Requirement** and **Classification**.

## Section coverage result

All 89 numbered source sections are represented.

Section 89's core discovery principle is extracted. Its final editorial hand-off to the Schema and Interoperability Model is correctly excluded as a Discovery and Resolution requirement.

---

# 3. Review finding and completed remediation

## Finding REM-08R-F01 — Section 84 operation decomposition

The initial Part 17 extraction grouped all sixteen Section 84 API operations under one identifier.

Because each operation is independently testable, the review required separate traceability.

## Remediation

Part 17 now assigns one requirement identifier to each operation, `REM-08-459` through `REM-08-474`.

The deferred exact endpoint design remains separate at `REM-08-475`. The fifteen Section 85 invariants continue at `REM-08-476` through `REM-08-490`, and Part 18 continues without a gap at `REM-08-491`.

Parts 17 and 18 were updated together in one atomic remediation commit so the repository never contained a partially renumbered series.

## Verification

The remediated series was rechecked across all eighteen parts:

- 536 identifiers;
- no gaps;
- no duplicates;
- no missing Source, Requirement or Classification fields;
- all sixteen operations independently traceable;
- all downstream references and QA ranges consistent.

No remaining remediation is required.

---

# 4. Overall assessment

REM-08 is structurally complete and substantively faithful across all 536 entries.

The review confirmed correct treatment of:

- permanent Relay Identifiers and optional replaceable Handles;
- Handle resolution, bidirectional proof and reassignment;
- Identity Document discovery, versioning, authority and conflict handling;
- Repository and authorisation Service discovery;
- Record URI resolution through the current Repository;
- caching, freshness, negative caching and high-risk refresh;
- Provider migration, signed notices, redirects and failover;
- resolver hints, authentication, transparency, diversity and bootstrap;
- capability discovery and protocol-version negotiation;
- pseudonymity, privacy and legal-identity credential boundaries;
- search, discovery, ranking and impersonation resistance;
- blocking, moderation, suspension, deactivation and termination;
- all sixteen Section 84 resolution operations;
- all fifteen Section 85 resolution invariants;
- the Section 86 compliance scenario;
- all fourteen unresolved or deferred design items;
- all seventeen Section 88 provisional decisions;
- the final permanent-identity/current-Service principle.

Following the completed Section 84 remediation, no defect remains that blocks Requirements Catalogue generation.

---

# 5. Normative-strength audit

## 5.1 Explicit source modals

The audit compared source-attributed `MUST`, `SHOULD`, `MAY` and negative forms with the extracted requirement text.

No explicit source `MUST`, `MUST NOT`, `SHOULD`, `SHOULD NOT` or `MAY` was materially weakened, strengthened or reversed.

## 5.2 Declarative protocol behaviours

Declarative source statements were rendered as testable requirements where they define protocol behaviour or semantic boundaries.

Reviewed examples include:

- `REM-08-297`: the client selects a mutually supported protocol version;
- `REM-08-328`: legal-name disclosure is not required for resolution;
- `REM-08-343`: the Relay Identifier is the durable resolution reference;
- `REM-08-390`: a valid resolver signature identifies the responding resolver;
- `REM-08-452`: the resolver registry is a directory, not a central identity owner;
- `REM-08-536`: permanent identity resolves to current Services without confusing names, servers or applications for the identity.

These express source-defined semantics and do not invent new design choices.

## 5.3 Source “requires” statements

Section 79's signed-document, update-chain, conflict-detection, authority-based resolution and eventual-propagation requirements remain mandatory at `REM-08-438` through `REM-08-442`.

Temporary stale results remain permitted, while undetectable arbitrary reassignment remains disallowed at recommendation strength.

## 5.4 Compliance scenario strength

The Section 86 preamble says a basic implementation “should” pass the scenario.

The extracted scenario behaviours therefore remain `SHOULD` requirements. The named identities, Providers, Handles and URI values remain explicitly non-normative test fixtures.

---

# 6. Qualification and boundary audit

## 6.1 Identity and locator boundaries

The Relay Identifier remains the permanent identity reference.

Handles, Service URLs, Provider locations, resolver hints, fingerprints, display names and applications remain replaceable or non-authoritative aids. None is promoted into the identity itself.

## 6.2 Authority boundaries

The current Provider is not the sole identity-update authority.

Capability documents, resolver signatures, search ranking, migration notices, mirrors, backup endpoints and resolver registries cannot override identity authority.

Destination write authority does not activate prematurely during migration.

## 6.3 Freshness and availability boundaries

Cached, stale, offline and negatively cached results retain their distinct freshness qualifications.

Repository or Service unavailability does not imply that the Relay Identity does not exist.

High-risk actions retain fresh-resolution requirements, and event notifications cannot replace fresh resolution and verification.

## 6.4 Discovery, moderation and interaction boundaries

Search and discovery remain separate from cryptographic resolution.

Moderation and blocking remain separate from resolution status and interaction permission.

A valid identity may be hidden, blocked, pseudonymous, suspended at its Repository, or temporarily unreachable without becoming cryptographically unresolved.

## 6.5 Privacy boundaries

Public-resolution disclosure remains minimised for interoperability.

Legal-identity credentials remain separate from resolution, and sensitive legal identity is not exposed merely because an application can resolve a Relay Identifier.

Resolver transparency remains subject to private-detail minimisation.

---

# 7. Non-normative, unresolved and provisional audit

## 7.1 Non-normative material

Eighty entries are explicitly marked as non-normative examples, design options, considerations, contexts or test fixtures.

Illustrative JSON, text labels, URI forms, capability lists, cache values, UI controls, resolver topologies, event names and scenario values do not create unsupported conformance obligations.

## 7.2 Open and deferred questions

Fourteen unresolved or deferred items remain explicit:

- final Handle syntax at `REM-08-063`;
- exact resolution endpoint design at `REM-08-475`; and
- all twelve Section 87 questions at `REM-08-507` through `REM-08-518`.

No identifier method, publication system, resolver network, Root Authority custody method, Handle format, reassignment interval, warning duration, disagreement algorithm, privacy boundary, recovery fallback, transparency-log rule, offline-evidence profile or endpoint design is invented.

## 7.3 Provisional v0.1 decisions

All seventeen Section 88 assumptions remain explicitly marked **Provisional v0.1 Decision** at `REM-08-519` through `REM-08-535`.

The optional hybrid first implementation retains both its provisional marker and explicit permission strength.

---

# 8. Required-operation and invariant audit

## Resolution operations

All sixteen Section 84 operations are independently traceable at `REM-08-459` through `REM-08-474`, covering:

- Relay Identifier and Handle resolution;
- Handle-binding verification;
- current and historical Identity Document reads;
- Identity Document chain verification;
- Service Descriptor and capability reads;
- migration and identity status;
- cached-resolution refresh;
- stale-document, fork and conflict detection;
- Record URI resolution to the current Repository;
- signed migration-notice retrieval.

The exact endpoint design remains deferred rather than editorially selected.

## Resolution invariants

All fifteen Section 85 invariants are present at `REM-08-476` through `REM-08-490`.

They preserve Handle and Provider changes without identifier change, Provider-independent replacement authority, independent response verification, non-authoritative ranking, mirror and redirect protections, detectable conflicts, availability/existence separation, pseudonymity, moderation-status separation and permanent non-reassignment after termination.

---

# 9. Omission and duplication audit

No missing numbered source section or material conceptual omission remains.

No duplicate identifier or contradictory duplicate obligation is present.

Repeated concepts across operational sections, invariants, the compliance scenario and provisional decisions are source-authored reinforcement. Later catalogue generation may consolidate equivalent obligations while preserving every REM source reference.

---

# 10. Terminology audit

Relay Identifier, Handle, Identity Document, Service Descriptor, Resolver, Discovery Service, Repository Service, authorisation Service, Root Authority, Record URI, migration notice, Checkpoint, Provider, controller and resolution conflict are used consistently.

Identity authority remains distinct from Provider operation, resolver provenance, search ranking, Service capability and moderation policy.

No terminology inconsistency blocks catalogue generation.

---

# 11. Final review verdict

## Verdict: **Verified after remediation — ready for Requirements Catalogue generation**

REM-08 completely covers the authoritative Discovery and Resolution Model, is continuously numbered, preserves normative strength and qualifications, independently traces the Section 84 operations, and keeps non-normative, unresolved and provisional material visibly distinct.

The Section 84 decomposition finding has been fully remediated and reverified. No blocking omission, normative-status defect, identifier defect or material ambiguity remains.

The next approved editorial step is generation of the Discovery and Resolution Requirements Catalogue from the reviewed REM-08 series.

---

# 12. Final editorial QA

This review has been checked for:

- all eighteen REM-08 parts and all 89 source sections;
- continuous range `REM-08-001` through `REM-08-536`;
- completed Section 84 operation decomposition;
- evidence-based modal-strength analysis;
- complete operation and invariant coverage;
- preservation of authority, freshness, privacy and availability qualifications;
- preservation of fourteen unresolved or deferred items;
- preservation of seventeen provisional decisions;
- preservation of eighty non-normative entries;
- absence of invented resolutions;
- a clear post-remediation catalogue-readiness verdict.
