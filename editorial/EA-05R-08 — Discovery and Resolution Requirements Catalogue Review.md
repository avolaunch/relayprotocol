# EA-05R-08 — Discovery and Resolution Requirements Catalogue Review

**Editorial Programme:** EA-05R — Requirements Catalogue Review

**Subsystem:** Discovery and Resolution

**Review Target:** EA-05-08 Parts 1–23

**Status:** Complete

---

# 1. Purpose

This review evaluates the complete EA-05-08 Discovery and Resolution Requirements Catalogue for source coverage, REM traceability, identifier continuity, normative-strength preservation, requirement structure, terminology, duplication, invariant linkage, treatment of non-normative material, preservation of unresolved and provisional material, verified REM-review controls, and readiness for canonical assembly.

The review introduces no protocol behaviour, does not answer any open or deferred design question, and does not remove or promote any provisional marker.

---

# 2. Authoritative review corpus

The review used:

- `design-notes/08-discovery-and-resolution-model.md`;
- `rem/REM-08 Part 1` through `rem/REM-08 Part 18`;
- `rem/REM-08R-01 — Discovery and Resolution Requirement Extraction Review.md`;
- `editorial/EA-03 Protocol Invariants.md`;
- `editorial/EA-04 Canonical Terminology Map.md`; and
- `editorial/EA-05-08 Part 1` through `editorial/EA-05-08 Part 23`.

The authoritative design note remains the sole normative source. The verified REM extraction provides the catalogue's immediate traceability layer without overriding that source.

---

# 3. Review controls and results

| Control | Result | Evidence |
|---|---|---|
| Source-section coverage | Pass | Sections 1–89 are represented across Parts 1–23 |
| REM coverage | Pass | REM-08-001 through REM-08-536 are normatively represented or explicitly accounted for |
| REL-RES continuity | Pass after remediation | REL-RES-001 through REL-RES-244 are continuous and unique |
| Required requirement fields | Pass | All 244 requirements contain title, level, normative keyword, statement, rationale, source and related-invariant treatment |
| Normative keyword use | Pass | Every declared operative keyword is explicitly emphasised in its statement |
| Duplicate identifiers, titles and statements | Pass after remediation | No duplicate identifier, title or identical normative statement remains |
| Authoritative traceability | Pass | Every catalogue requirement cites one or more REM-08 entries and the authoritative design note |
| Canonical terminology | Pass | No competing protocol definition or unsupported replacement vocabulary was introduced |
| Related-invariant treatment | Pass | Every requirement contains invariant treatment and every cited CI/AI identifier exists in EA-03 |
| Non-normative treatment | Pass | All eighty examples, options, considerations, contexts and fixtures remain non-normative |
| Compliance-scenario strength | Pass | REL-RES-242 retains Section 86 SHOULD strength; scenario identities and literal values remain non-normative |
| Open-question preservation | Pass | REM-08-063, REM-08-475 and REM-08-507 through REM-08-518 remain unresolved |
| Provisional-status preservation | Pass after remediation | All seventeen Section 88 assumptions remain provisional; sixteen non-modal assumptions remain unnumbered |
| Verified REM remediation | Pass | All sixteen Section 84 required-equivalent operations remain represented after REM-08R-01 remediation |
| Resolution-invariant coverage | Pass | All fifteen Section 85 invariants remain individually traceable |
| Model-boundary treatment | Pass | The Section 89 completion boundary imports no Schema and Interoperability Model requirement |

---

# 4. Coverage and sequence verification

| Catalogue parts | Source sections | REM range | REL-RES range | Requirement count |
|---:|---:|---:|---:|---:|
| 1–5 | 1–10 | REM-08-001–075 | REL-RES-001–030 | 30 |
| 6–10 | 11–25 | REM-08-076–172 | REL-RES-031–070 | 40 |
| 11–15 | 26–50 | REM-08-173–319 | REL-RES-071–128 | 58 |
| 16–20 | 51–75 | REM-08-320–419 | REL-RES-129–196 | 68 |
| 21–23 | 76–89 | REM-08-420–536 | REL-RES-197–244 | 48 |
| **Total** | **1–89** | **REM-08-001–536** | **REL-RES-001–244** | **244** |

Identifier scanning confirms no gap, duplicate, reassignment or out-of-order transition across part boundaries.

## 4.1 Normative-keyword distribution

| Keyword | Requirements |
|---|---:|
| MUST | 47 |
| MUST NOT | 44 |
| SHOULD | 62 |
| SHOULD NOT | 9 |
| MAY | 73 |
| MUST / MUST NOT | 6 |
| MAY / MUST NOT | 1 |
| MUST NEVER | 2 |
| **Total** | **244** |

Every compound declaration preserves all operative source effects in the statement. The two `MUST NEVER` declarations retain the source's absolute non-reassignment language.

---

# 5. Non-normative, unresolved and provisional treatment

## 5.1 Non-normative material

Eighty REM entries remain explicitly accounted for as examples, design options, considerations, contexts or test fixtures. Illustrative JSON, labels, URIs, cache examples, interface controls, resolver topologies, event names and scenario values generate no unsupported ordinary requirement.

In particular, REM-08-492 remains a non-normative compliance fixture. REL-RES-242 represents only the source recommendation that a basic implementation should pass the Section 86 scenario.

## 5.2 Open and deferred design

All fourteen unresolved or deferred items remain outside ordinary requirement numbering:

- REM-08-063: final Handle syntax;
- REM-08-475: exact resolution endpoint design; and
- REM-08-507 through REM-08-518: all twelve Section 87 questions.

No Handle syntax, endpoint design, identifier method, publication system, resolver network, Root Authority custody method, reassignment interval, warning duration, conflict algorithm, privacy boundary, recovery fallback, transparency-log rule or offline-evidence profile is invented.

## 5.3 Provisional v0.1 decisions

All seventeen Section 88 assumptions at REM-08-519 through REM-08-535 remain explicitly provisional.

REM-08-519 through REM-08-534 are non-modal assumptions and remain individually accounted for without ordinary REL-RES identifiers. REM-08-535 alone contains an explicit `MAY`; REL-RES-243 preserves both that permission and its provisional status.

No provisional assumption is presented as settled permanent design.

## 5.4 Verified extraction remediation

REM-08R-01 found that Section 84's grouped operation extraction prevented independent operation-level traceability. The verified REM remediation created REM-08-459 through REM-08-474.

REL-RES-226 cites every one of those sixteen identifiers and enumerates all sixteen required-equivalent operations. The exact endpoint design remains deferred at REM-08-475.

---

# 6. Findings and completed remediations

## EA-05R-08-F01 — Duplicate invariant catalogue labels and statement

**Severity:** Low

**Affected scope:** EA-05-08 Part 22, REL-RES-235 and REL-RES-241.

Part 22 initially repeated an existing title for the read-only-mirror constraint and repeated the terminated-identifier statement verbatim. Both sources require traceability, but identical catalogue labels and statements weaken duplicate detection.

### Resolution

**Resolved.** REL-RES-235 now uses the unique title “Read-Only Mirror Canonical-Writer Invariant”. REL-RES-241 preserves absolute `MUST NEVER` force while stating that a terminated Relay Identifier is never assigned to another identity. No identifier, source, qualification, rationale or invariant link was removed.

Remediation commit: `b4f3761ce0c81358b1c94aae12429131968d9555`.

## EA-05R-08-F02 — Non-modal provisional assumptions assigned ordinary identifiers

**Severity:** Medium

**Affected scope:** EA-05-08 Part 23.

The initial Part 23 draft assigned ordinary REL-RES identifiers to all seventeen Section 88 assumptions. Sixteen of those sources contain no explicit RFC 2119 modal. That treatment departed from the verified EA convention used for non-modal provisional assumptions.

### Resolution

**Resolved.** REM-08-519 through REM-08-534 now remain individually listed and visibly provisional without ordinary catalogue identifiers. REM-08-535 retains REL-RES-243 because it explicitly says the first implementation `MAY` use a hybrid. The core principle is continuously renumbered to REL-RES-244. No provisional assumption was deleted, strengthened or settled.

Remediation commit: `de9f46f6176d86c5723fe213f821ba2634888790`.

---

# 7. Review notes

## 7.1 Deliberate source restatements

The termination non-reassignment rule appears once as the Section 75 lifecycle requirement at REL-RES-196 and again as the Section 85 invariant at REL-RES-241. This is deliberate source traceability, not duplicate requirement generation; the catalogue statements are distinct and retain the same absolute source rule.

The read-only-mirror rule similarly appears in operational and invariant contexts without duplicate titles or identical statements.

## 7.2 Required-equivalent operations and deferred endpoint design

REL-RES-226 consolidates the common SHOULD-level operation set while citing REM-08-459 through REM-08-474 individually. Consolidation does not select an endpoint path, transport, request schema or response schema.

## 7.3 Resolution invariants

REL-RES-227 through REL-RES-241 preserve all fifteen Section 85 invariants, including Handle and Provider continuity, independent verification, conflict visibility, status separation, migration authority and absolute identifier non-reassignment.

## 7.4 Final principle and model boundary

REL-RES-244 preserves the complete Section 89 rule: Relay resolves permanent identity to current Services and does not mistake a current name, server or application for the identity itself. The completion boundary imports no later-model requirement.

---

# 8. Review verdict

EA-05-08 passes the completed subsystem-level editorial review.

Verification confirms:

- Sections 1–89 are fully covered;
- REM-08-001 through REM-08-536 are completely accounted for;
- REL-RES-001 through REL-RES-244 are continuous and unique;
- all 244 requirements contain the required catalogue fields;
- every declared operative keyword appears explicitly in its statement;
- no duplicate identifier, title or identical normative statement remains;
- every requirement cites REM evidence and the authoritative design note;
- every cited invariant identifier exists in EA-03;
- all eighty non-normative entries remain non-normative;
- all fourteen open or deferred questions remain unresolved;
- all seventeen Section 88 assumptions remain visibly provisional;
- only the explicit provisional `MAY` generates an ordinary requirement;
- all sixteen required-equivalent operations remain represented;
- all fifteen Section 85 invariants remain traceable; and
- the Section 89 model boundary remains intact.

EA-05R-08 is complete and EA-05-08 is ready for canonical assembly. Canonical assembly must preserve all unresolved-question accounting and provisional markers and must not present either category as settled permanent design.

---

# 9. Completion checklist

- [x] All twenty-three catalogue parts were reviewed.
- [x] All source sections were checked for coverage.
- [x] REL-RES-001 through REL-RES-244 were checked for continuity and uniqueness.
- [x] All required requirement fields were checked.
- [x] Declared normative keywords were checked against statement emphasis.
- [x] Duplicate identifiers, titles and normative statements were checked.
- [x] REM and authoritative-source traceability were checked.
- [x] Related-invariant identifiers were validated against EA-03.
- [x] Non-normative examples, options and fixtures remain non-normative.
- [x] Section 86 remains at SHOULD strength.
- [x] All fourteen unresolved or deferred items remain unresolved.
- [x] All seventeen Section 88 assumptions remain provisional.
- [x] Non-modal provisional assumptions remain unnumbered.
- [x] The REM-08 Section 84 remediation remains preserved.
- [x] All fifteen Section 85 invariants remain represented.
- [x] No Schema and Interoperability Model requirement was imported.

---

# Document status

**Complete**
