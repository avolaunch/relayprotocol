# EA-05R-09 — Schema and Interoperability Requirements Catalogue Review

**Editorial Programme:** EA-05R — Requirements Catalogue Review

**Subsystem:** Schema and Interoperability

**Review Target:** EA-05-09 Parts 1–23

**Status:** Complete

---

# 1. Purpose

This review evaluates the complete EA-05-09 Schema and Interoperability Requirements Catalogue for source coverage, REM traceability, identifier continuity, normative-strength preservation, requirement structure, terminology, duplication, invariant linkage, treatment of non-normative material, preservation of unresolved and provisional material, verified REM-review controls, and readiness for canonical assembly.

The review introduces no protocol behaviour, answers no open or deferred design question, and removes or promotes no provisional marker.

---

# 2. Authoritative Review Corpus

The review used:

- `design-notes/09-schema-and-interoperability-model.md`;
- `rem/REM-09 Part 1` through `rem/REM-09 Part 23`;
- `rem/REM-09R-01 — Schema and Interoperability Requirement Extraction Review.md`;
- `editorial/EA-03 Protocol Invariants.md`;
- `editorial/EA-04 Canonical Terminology Map.md`; and
- `editorial/EA-05-09 Part 1` through `editorial/EA-05-09 Part 23`.

The authoritative design note remains the sole normative source. The verified REM extraction provides the catalogue's immediate traceability layer without overriding that source.

---

# 3. Review Controls and Results

| Control | Result | Evidence |
|---|---|---|
| Source-section coverage | Pass | Sections 1–105 are represented across Parts 1–23 |
| REM coverage | Pass after remediation | REM-09-001 through REM-09-432 are normatively represented or explicitly accounted for |
| REL-SCH continuity | Pass | REL-SCH-001 through REL-SCH-315 are continuous and unique |
| Required requirement fields | Pass | All 315 requirements contain title, level, normative keyword, statement, rationale, source and related-invariant treatment |
| Normative keyword use | Pass | Every declared operative keyword is explicitly emphasised in its statement |
| Duplicate identifiers, titles and statements | Pass after remediation | No duplicate identifier, title or identical normative statement remains |
| Authoritative traceability | Pass | Every catalogue requirement cites one or more REM-09 entries and the authoritative design note |
| Canonical terminology | Pass | No competing protocol definition or unsupported replacement vocabulary was introduced |
| Related-invariant treatment | Pass | All 665 CI/AI citations resolve to identifiers present in EA-03 |
| Non-normative treatment | Pass | All seventy-one examples, options, considerations, contexts and fixtures remain non-normative |
| Compliance-scenario strength | Pass | REL-SCH-298 through REL-SCH-314 preserve Section 102 SHOULD strength except the source-permitted Migration Profile MAY |
| Open-question preservation | Pass | Fifteen unresolved or deferred entries remain unresolved |
| Provisional-status preservation | Pass | All eighteen Section 104 assumptions remain provisional and unnumbered |
| Verified REM remediation | Pass | All twenty-one Section 100 operations remain independently traceable |
| Schema-invariant coverage | Pass | All fifteen Section 101 invariants remain individually traceable |
| Model-boundary treatment | Pass | The Section 105 handoff imports no Event and Synchronisation requirement |
| MASTER_INDEX preservation | Pass | Blob SHA remains `139640fc15f3da4be1715c922595586f38b6035e` |

---

# 4. Coverage and Sequence Verification

| Catalogue parts | Source sections | REM range | REL-SCH range | Requirement count |
|---:|---:|---:|---:|---:|
| 1–4 | 1–20 | REM-09-001–076 | REL-SCH-001–046 | 46 |
| 5–8 | 21–40 | REM-09-077–157 | REL-SCH-047–113 | 67 |
| 9–12 | 41–60 | REM-09-158–225 | REL-SCH-114–162 | 49 |
| 13–16 | 61–80 | REM-09-226–293 | REL-SCH-163–217 | 55 |
| 17–20 | 81–100 | REM-09-294–368 | REL-SCH-218–282 | 65 |
| 21–23 | 101–105 | REM-09-369–432 | REL-SCH-283–315 | 33 |
| **Total** | **1–105** | **REM-09-001–432** | **REL-SCH-001–315** | **315** |

Identifier scanning confirms no gap, duplicate, reassignment or out-of-order transition across part boundaries.

## 4.1 Normative-Keyword Distribution

| Keyword | Requirements |
|---|---:|
| MUST | 87 |
| MUST NOT | 43 |
| SHOULD | 91 |
| SHOULD NOT | 10 |
| MAY | 74 |
| MUST / MUST NOT | 8 |
| MAY / MUST | 2 |
| **Total** | **315** |

Every compound declaration preserves all operative source effects in its statement.

---

# 5. Non-Normative, Unresolved and Provisional Treatment

## 5.1 Non-Normative Material

Seventy-one REM entries remain explicitly accounted for as examples, options, considerations, contexts or test fixtures. Illustrative identifiers, JSON fragments, namespace strings, profile names, support tables, UI messages and scenario actors generate no unsupported ordinary requirement.

Part 18 now names `REM-09-315` and `REM-09-316` independently so both lifecycle examples are machine-auditable without creating normative obligations.

## 5.2 Open and Deferred Design

All fifteen unresolved or deferred entries remain outside ordinary requirement numbering:

- `REM-09-016`: exact Schema Identifier syntax;
- `REM-09-056`: final Schema language;
- `REM-09-183`: portable rich-text representation; and
- `REM-09-402` through `REM-09-413`: all twelve Section 103 questions.

No Schema language, storage topology, namespace-proof mechanism, core-governance body, unknown-field rule, inheritance model, rich-text format, Translation Profile signing system, advisory authority, executable-Record policy, minimum profile set or licence is invented.

## 5.3 Provisional v0.1 Decisions

All eighteen Section 104 assumptions at `REM-09-414` through `REM-09-431` remain explicitly provisional, individually accounted for and unnumbered. The exact Schema Identifier syntax also remains a provisional design boundary at `REM-09-016`.

No provisional assumption is presented as settled permanent design.

## 5.4 Verified Extraction Remediation

REM-09R-01 decomposed Section 100 into twenty-one independently traceable operations at `REM-09-347` through `REM-09-367`.

REL-SCH-261 through REL-SCH-281 preserve that decomposition with mandatory strength. REL-SCH-282 separately preserves the first-reference shared-Registry limitation without weakening operation coverage.

---

# 6. Findings and Completed Remediations

## EA-05R-09-F01 — Range Shorthand Obscured One Non-Normative Identifier

**Severity:** Low

**Affected scope:** EA-05-09 Part 18.

Part 18 initially accounted for `REM-09-315–316` using range shorthand. The meaning was present, but exact identifier scanning could not independently verify `REM-09-316`.

### Resolution

**Resolved.** The two lifecycle examples are now listed as `REM-09-315` and `REM-09-316` separately. Neither was promoted into a normative requirement.

Remediation commit: `f1cf070066154731e33bf2672995299fd1ac38b1`.

## EA-05R-09-F02 — Source-Authored Invariant Restatement Collisions

**Severity:** Low

**Affected scope:** EA-05-09 Part 21.

Two invariant titles repeated earlier catalogue titles, and the published-Schema non-rewrite invariant repeated an earlier statement verbatim. The underlying repetition is source-authored and consistent, but unique catalogue labels and wording improve duplicate controls.

### Resolution

**Resolved.** REL-SCH-284, REL-SCH-287 and REL-SCH-296 use unique invariant titles; REL-SCH-284 states the same prohibition as “must not undergo silent rewriting”. Identifiers, citations, normative strength, qualifications, rationales and invariant links are unchanged.

Remediation commit: `a3940b8f6c4e204ad4cce658f1d5b1a3553d5c6a`.

---

# 7. Review Notes

## 7.1 Schema Authority, Meaning and Record Ownership

Schema publication and interpretation do not confer ownership of Records. Provider custody, Registry rank, Application support and Schema Publisher authority remain distinct.

## 7.2 Compatibility, Migration and Translation

Compatibility declarations, aliases and Translation Profiles do not imply lossless conversion. Translation preserves provenance and discloses information loss; lossy migration retains its approval and disclosure controls.

## 7.3 Unknown Content, Safety and Execution

Unknown but structurally valid Schemas, Records, extensions and Blobs remain preservable without being interpreted or executed. Schema validity does not guarantee content safety or factual truth.

## 7.4 Required Operations and Invariants

REL-SCH-261 through REL-SCH-281 preserve all twenty-one required v0.1 operations independently. REL-SCH-283 through REL-SCH-297 preserve all fifteen Section 101 invariants without consolidating away source traceability.

## 7.5 Compliance Scenario and Final Principle

REL-SCH-298 through REL-SCH-314 preserve the complete recommended scenario while keeping literal actors and identifiers non-normative. REL-SCH-315 preserves cooperation and anti-lock-in force. The closing handoff imports no later-model requirement.

---

# 8. Review Verdict

EA-05-09 passes the completed subsystem-level editorial review.

Verification confirms:

- Sections 1–105 are fully covered;
- REM-09-001 through REM-09-432 are completely accounted for;
- REL-SCH-001 through REL-SCH-315 are continuous and unique;
- all 315 requirements contain the required catalogue fields;
- every declared operative keyword appears explicitly in its statement;
- no duplicate identifier, title or identical normative statement remains;
- every requirement cites REM evidence and the authoritative design note;
- all cited CI/AI identifiers exist in EA-03;
- all seventy-one non-normative entries remain non-normative;
- all fifteen unresolved or deferred items remain unresolved;
- all eighteen Section 104 assumptions remain visibly provisional and unnumbered;
- all twenty-one required operations remain independently represented;
- all fifteen Section 101 invariants remain traceable; and
- the Section 105 model boundary remains intact.

EA-05R-09 is complete and EA-05-09 is ready for canonical assembly. Canonical assembly must preserve all unresolved-question accounting and provisional markers and must not present either category as settled permanent design.

---

# 9. Completion Checklist

- [x] All twenty-three catalogue parts were reviewed.
- [x] All source sections were checked for coverage.
- [x] REL-SCH-001 through REL-SCH-315 were checked for continuity and uniqueness.
- [x] All required requirement fields were checked.
- [x] Declared normative keywords were checked against statement emphasis.
- [x] Duplicate identifiers, titles and normative statements were checked.
- [x] REM and authoritative-source traceability were checked.
- [x] Related-invariant identifiers were validated against EA-03.
- [x] Non-normative examples, options and fixtures remain non-normative.
- [x] Section 102 scenario strength and fixture treatment remain intact.
- [x] All fifteen unresolved or deferred items remain unresolved.
- [x] All eighteen Section 104 assumptions remain provisional and unnumbered.
- [x] The REM-09 Section 100 remediation remains preserved.
- [x] All fifteen Section 101 invariants remain represented.
- [x] No Event and Synchronisation Model requirement was imported.
- [x] MASTER_INDEX.md remained unchanged.

---

# Document Status

**Complete**
