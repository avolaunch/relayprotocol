# REM-10R-01 — Event and Synchronisation Requirement Extraction Review

## Document status

**Canonical requirement-extraction review**

This document reviews the completed REM-10 extraction series against the authoritative source model, `design-notes/10-event-and-synchronisation-model.md`.

The review covers all twenty-eight extraction parts, Sections 1–127 and identifiers `REM-10-001` through `REM-10-472`.

The source model is authoritative. The extraction matrices do not override source wording where the two differ.

---

# 1. Review objectives

The review verifies:

1. complete source-section coverage;
2. continuous and unique requirement numbering;
3. traceability to source statements;
4. preservation of mandatory, recommended, permitted and negative modal strength;
5. absence of unsupported normative promotion;
6. absence of material omission;
7. independent traceability of conformance controls and required operations;
8. preservation of canonical-state, authority, privacy, ordering, revocation, migration and recovery qualifications;
9. preservation of non-normative examples, options, contexts, rationales, threats and fixtures;
10. preservation of unresolved questions;
11. preservation of provisional Relay v0.1 assumptions;
12. separation of Event delivery from canonical Repository and Identity authority;
13. separation of Subscription access from Repository-operation authority;
14. separation of protocol Events, derived Events and user notifications; and
15. separation of review findings from acceptable source-authored repetition.

The review does not redesign the Event and Synchronisation Model or resolve its open questions.

---

# 2. Coverage and numbering audit

| Parts | Source sections | Requirement range | Result |
|---|---:|---:|---|
| 1–5 | 1–25 | REM-10-001–080 | Covered |
| 6–10 | 26–50 | REM-10-081–155 | Covered |
| 11–15 | 51–75 | REM-10-156–226 | Covered |
| 16–20 | 76–100 | REM-10-227–306 | Covered |
| 21–24 | 101–120 | REM-10-307–366 | Covered |
| 25–28 | 121–127 | REM-10-367–472 | Covered |

## Numbering result

- 472 identifiers are present.
- The sequence is continuous from `REM-10-001` through `REM-10-472`.
- No duplicate identifier is present.
- Every entry contains **Source**, **Requirement** and **Classification**.
- All twenty-eight part ranges and QA endpoints agree with the cross-file sequence.

## Section coverage result

All 127 numbered source sections are represented.

Section 127's core Event principle is extracted. Its closing handoff to the Provider and Service Compliance Model is correctly excluded as programme context rather than a Model 10 requirement.

---

# 3. Review finding and completed remediation

## Finding REM-10R-F01 — Truncated provisional-decision sentence form

The initial Part 28 draft preserved all nineteen Section 126 assumptions and their provisional status, but shortened the wording after the marker to fragments such as “that canonical Repository changes…”.

The meaning and status were intact, but the sentence form was less independently readable than the established REM convention.

## Remediation

Part 28 now states each entry as:

> **Provisional v0.1 Decision:** Relay v0.1 provisionally assumes …

No assumption was deleted, strengthened, settled or assigned permanent status. The two explicit provisional `MAY` effects remain visible.

Remediation commit: `18c9bd629f2a284553165f463c85a24f84e49c46`.

## Verification

The remediated series was rechecked across all twenty-eight parts:

- 472 identifiers;
- no gaps;
- no duplicate identifiers;
- no missing Source, Requirement or Classification fields;
- all eleven conformance controls independently traceable;
- all twenty-six required operations independently traceable;
- all fifteen invariants independently traceable; and
- all downstream references and QA ranges consistent.

No remaining remediation is required.

---

# 4. Overall assessment

REM-10 is structurally complete and substantively faithful across all 472 entries.

The review confirmed correct treatment of:

- Event definition, purpose and canonical-state boundaries;
- Event Source, Subject, Type, Identifier and Cursor semantics;
- stream-scoped ordering and cross-Repository ordering limits;
- Event payload minimisation and canonical confirmation;
- Commit references and transactional publication;
- Subscription authority, filtering, duration and revocation;
- webhook, pull, persistent and queue delivery;
- delivery signing, replay protection, at-least-once delivery and idempotency;
- retry, dead-letter handling, batching and coalescing;
- security-critical Event treatment;
- private, encrypted and public Event boundaries;
- deletion and Permission-revocation propagation;
- migration stream boundaries and cursor portability;
- full, incremental, collection, Record, Snapshot and Event-assisted Synchronisation;
- Change Sets, partial Snapshots, Local Views, Gaps and Backfill;
- Replay authority and post-revocation limits;
- offline, multi-device, Mirror, backup, Index, feed and notification Synchronisation;
- aggregation, Firehose decentralisation and Event provenance;
- Event Schema, unknown Event Type, versioning and permission minimisation;
- spoofing, automation loops, correlation, causation and Synchronisation audit;
- receipts, failures, forks, recovery, Schema and Blob Synchronisation;
- rate limiting, Backpressure and subscriber lag;
- multi-Provider Event Sources, cross-source coordination and consistency boundaries;
- protocol Events versus user notifications;
- Event correction, cancellation and auditable history;
- all eleven Section 121 conformance requirements;
- all twenty-six Section 122 required operations;
- all fifteen Section 123 invariants;
- the complete Section 124 compliance scenario;
- all unresolved questions and provisional assumptions; and
- the final awareness-with-canonical-proof principle.

No defect remains that blocks Requirements Catalogue generation.

---

# 5. Normative-strength audit

## 5.1 Explicit source modals

The audit compared source-attributed mandatory, recommended, permitted and negative forms with the extracted requirements.

No explicit source `MUST`, `MUST NOT`, `SHOULD`, `SHOULD NOT` or `MAY` was materially weakened, strengthened or reversed. The sole source `MUST NEVER` authority boundary remains at `REM-10-289`.

## 5.2 Declarative protocol behaviours

Declarative source statements were rendered as testable requirements only where they define protocol behaviour or a semantic boundary.

Reviewed examples include:

- Events remain signals rather than automatically canonical state;
- Repositories remain the source of Record truth;
- Event access remains part of the Permission Model;
- feed entries remain projections;
- Provider operational Events remain Provider assertions;
- Synchronisation receipts remain evidence of consumer claims; and
- the core principle preserves signed Repository and Identity Document proof authority.

These preserve source semantics without inventing transports, schemas, cursor formats, retention periods, algorithms or endpoints.

## 5.3 Compliance scenario strength

The Section 124 preamble says a basic implementation “should” pass the scenario.

The extracted scenario behaviours therefore remain `SHOULD` requirements. Named actors, Providers, identifiers, cursors, Commits, Record URI and Event Type strings remain explicitly non-normative fixtures.

## 5.4 Provisional-source treatment

The extraction preserves three provisional categories:

- `REM-10-013`: unresolved exact Event serialisation;
- `REM-10-101`: provisional v0.1 at-least-once delivery at explicit `SHOULD` strength; and
- `REM-10-453` through `REM-10-471`: all nineteen Section 126 provisional assumptions.

The two explicit Section 126 permissions for signed webhooks and deferred private-Event encryption remain visible without promoting the other non-modal assumptions into permanent obligations.

---

# 6. Qualification and boundary audit

## 6.1 Event awareness and canonical authority

Events accelerate awareness but do not replace canonical signed Repository, Identity Document, authorisation or authority state.

Delivery authenticity does not prove that a referenced canonical Record exists. Receivers retain canonical-confirmation and verification responsibilities.

## 6.2 Permission and revocation

Subscription and Event access cannot exceed existing Permission authority. Event receipt does not grant Repository-write authority.

Permission revocation remains canonically enforced even when Event delivery is delayed, and protected Subscription delivery terminates under the revoked Grant.

## 6.3 Ordering, duplicates and recovery

Event Cursor ordering remains scoped to one Event Stream unless shared ordering is explicitly defined. Timestamp or aggregator ordering cannot establish universal cross-Repository truth.

At-least-once delivery retains retry identity and idempotent-processing controls. Gaps remain detectable and recoverable through canonical Commit Synchronisation, Snapshots, collection Synchronisation or migration mapping as applicable.

## 6.4 Privacy, visibility and derived state

Private Event metadata remains excluded from public streams. Encryption cannot defeat duplicate or order detection.

Technical visibility remains separate from usage rights and legal restrictions. Derived Events, feeds, notifications, aggregation sequences and Local Views remain distinguishable from canonical Repository state.

## 6.5 Migration, forks and consistency

Migration establishes explicit source and destination Event Stream boundaries and does not replay history as new activity.

Forks stop ordinary linear Synchronisation until resolved. Strong-consistency operations remain directly enforced by authoritative Services; eventual Event delivery cannot weaken their canonical decisions.

---

# 7. Non-normative, unresolved and provisional audit

## 7.1 Non-normative material

Eighty-two entries are explicitly classified as non-normative examples, options, contexts, rationales, threats or fixtures.

Illustrative JSON, Event Type strings, cursors, Commit numbers, state labels, actors, transports, messages, workflows and scenario values create no unsupported protocol obligation.

## 7.2 Open and deferred questions

Thirteen unresolved or deferred items remain explicit:

- exact Event serialisation at `REM-10-013`; and
- all twelve Section 125 questions at `REM-10-441` through `REM-10-452`.

No transport set, cursor format, minimum retention, signing unit, private-Event encryption scope, collection-completeness proof, migration mapping, Firehose standard, core Event namespace, coalescing rule, offline-Commit integration or independent recovery channel is invented.

## 7.3 Provisional v0.1 decisions

The at-least-once assumption remains explicitly provisional at `REM-10-101`.

All nineteen Section 126 assumptions remain explicitly marked **Provisional v0.1 Decision** at `REM-10-453` through `REM-10-471`.

No provisional assumption is presented as settled permanent design.

---

# 8. Conformance-operation and invariant audit

## Conformance controls

All eleven Section 121 controls are independently traceable at `REM-10-367` through `REM-10-377`.

## Required operations

All twenty-six Section 122 operations are independently traceable at `REM-10-378` through `REM-10-403`.

Public Firehose aggregation and encrypted Event payloads remain separately optional for the first reference implementation at `REM-10-404`; that boundary does not weaken mandatory operation coverage.

## Event invariants

All fifteen Section 123 invariants are present at `REM-10-405` through `REM-10-419`.

They preserve notification/canonical separation, retry identity, duplicate safety, Permission scope, revocation termination, Commit references, stream-scoped cursor ordering, Gap Detection, authorised canonical recovery, migration boundaries, acceptance-before-success, derived Event attribution, private metadata, verified-state advancement and fork interruption.

---

# 9. Omission, duplication and terminology audit

No missing numbered source section or material conceptual omission remains.

No duplicate identifier or contradictory duplicate obligation is present.

Event, Event Type, Event Source, Event Subject, Event Cursor, Event Stream, Subscription, Delivery Endpoint, Delivery Attempt, Acknowledgement, Replay, Synchronisation Session, Change Set, Snapshot, Gap Detection, Backfill, Delivery Signature, Filtering Rule, Correlation Identifier, Pending Operation and Local View are used consistently.

Event awareness remains distinct from canonical truth, Permission authority, Repository-write authority, technical visibility, legal rights, derived state and Application presentation.

---

# 10. Final review verdict

## Verdict: **Verified after remediation — ready for Requirements Catalogue generation**

REM-10 completely covers the authoritative Event and Synchronisation Model, is continuously numbered, preserves normative strength and qualifications, independently traces conformance controls and required operations, and keeps non-normative, unresolved and provisional material visibly distinct.

No blocking omission, normative-status defect, identifier defect or material ambiguity remains.

The next approved editorial step is generation of the Event and Synchronisation Requirements Catalogue from the reviewed REM-10 series.

---

# 11. Final editorial QA

This review has been checked for:

- all twenty-eight REM-10 parts and all 127 source sections;
- continuous range `REM-10-001` through `REM-10-472`;
- all eleven Section 121 conformance controls;
- all twenty-six Section 122 required operations;
- all fifteen Section 123 invariants;
- complete Section 124 compliance coverage;
- preservation of authority, privacy, ordering, migration, revocation and recovery qualifications;
- preservation of thirteen unresolved or deferred entries;
- preservation of twenty provisional markers across `REM-10-101` and Section 126, plus the serialisation design boundary;
- preservation of eighty-two non-normative entries;
- absence of invented resolutions; and
- a clear post-remediation catalogue-readiness verdict.
