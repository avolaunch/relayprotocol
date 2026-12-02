# EA-05R-04 — Application and Permission Requirements Catalogue Review

**Editorial Programme:** EA-05R — Requirements Catalogue Review

**Subsystem:** Application and Permission

**Review Target:** EA-05-04 Parts 1–15

**Status:** Complete

---

# 1. Purpose

This review evaluates the complete EA-05-04 Application and Permission Requirements Catalogue for source coverage, REM traceability, identifier continuity, normative-strength preservation, requirement structure, terminology, duplication, invariant linkage, treatment of non-normative material and readiness for canonical assembly.

The review introduces no protocol behaviour and does not resolve the open questions in Section 68 or remove the provisional status of Section 69.

---

# 2. Authoritative review corpus

The review used:

- `design-notes/04-application-and-permission-model.md`;
- `rem/REM-04 Part 1` through `rem/REM-04 Part 15`;
- `rem/REM-04R-01 — Application and Permission Requirement Extraction Review.md`;
- `rem/REM-04R-02 — Application and Permission Requirement Extraction Remediation Verification.md`;
- `editorial/EA-03 Protocol Invariants.md`;
- `editorial/EA-04 Canonical Terminology Map.md`; and
- `editorial/EA-05-04 Part 1` through `editorial/EA-05-04 Part 15`.

The authoritative design source remains `design-notes/04-application-and-permission-model.md`.

---

# 3. Review controls and results

| Control | Result | Evidence |
|---|---|---|
| Source-section coverage | Pass | Sections 1–70 are represented across Parts 1–15 |
| REM coverage | Pass | REM-04-001 through REM-04-831 are normatively represented or explicitly accounted for as non-normative material |
| REL-APP continuity | Pass | REL-APP-001 through REL-APP-328 are continuous and unique |
| Required requirement fields | Pass | All 328 requirements contain title, level, normative keyword, statement, rationale, source and related-invariant treatment |
| Normative keyword use | Pass | Every declared keyword appears with established emphasis in its statement and preserves the source strength |
| Duplicate statements | Pass | No identical normative statement appears under more than one REL-APP identifier |
| Authoritative traceability | Pass | Every catalogue requirement cites one or more REM-04 entries and the authoritative design note section |
| Later-section leakage | Pass | No requirement is sourced to a section later than its catalogue-part scope |
| Canonical terminology | Pass | No replacement definition or unsupported physical vocabulary was introduced |
| Related-invariant linkage | Pass | 327 requirements cite one or more direct EA-03 relationships; REL-APP-324 explicitly records that none was identified |
| Example treatment | Pass | The 134 entries verified by REM-04R-02 as model examples generate no ordinary catalogue requirement |
| Compliance-scenario strength | Pass | REL-APP-300 through REL-APP-308 retain Section 67 `SHOULD` strength |
| Open-question preservation | Pass | REM-04-793 through REM-04-804 remain unresolved and generate no REL-APP identifier |
| Provisional-status preservation | Pass | REL-APP-309 through REL-APP-325 remain visibly marked `PROVISIONAL v0.1` |
| Model-boundary treatment | Pass | REM-04-831 generates no Application and Permission requirement |
| Core-principle preservation | Pass | REL-APP-326 through REL-APP-328 preserve temporary authority, limited authority and non-ownership |

---

# 4. Coverage and sequence verification

## 4.1 Catalogue parts

| Part | Source sections | REM range | REL-APP range | Requirement count |
|---:|---:|---:|---:|---:|
| 1 | 1–5 | REM-04-001–069 | REL-APP-001–032 | 32 |
| 2 | 6–10 | REM-04-070–148 | REL-APP-033–058 | 26 |
| 3 | 11–15 | REM-04-149–212 | REL-APP-059–077 | 19 |
| 4 | 16–20 | REM-04-213–273 | REL-APP-078–099 | 22 |
| 5 | 21–25 | REM-04-274–322 | REL-APP-100–110 | 11 |
| 6 | 26–30 | REM-04-323–390 | REL-APP-111–131 | 21 |
| 7 | 31–35 | REM-04-391–439 | REL-APP-132–149 | 18 |
| 8 | 36–40 | REM-04-440–494 | REL-APP-150–171 | 22 |
| 9 | 41–45 | REM-04-495–538 | REL-APP-172–189 | 18 |
| 10 | 46–50 | REM-04-539–595 | REL-APP-190–208 | 19 |
| 11 | 51–55 | REM-04-596–647 | REL-APP-209–244 | 36 |
| 12 | 56–60 | REM-04-648–693 | REL-APP-245–263 | 19 |
| 13 | 61–65 | REM-04-694–747 | REL-APP-264–283 | 20 |
| 14 | 66–67 | REM-04-748–792 | REL-APP-284–308 | 25 |
| 15 | 68–70 | REM-04-793–831 | REL-APP-309–328 | 20 |

The complete catalogue contains 328 requirements. Identifier scanning confirms no gap, duplicate or reassignment.

## 4.2 Normative-keyword distribution

| Keyword | Requirements |
|---|---:|
| MUST | 137 |
| MUST NOT | 49 |
| SHOULD | 71 |
| SHOULD NOT | 14 |
| MAY | 56 |
| NEED NOT | 1 |
| **Total** | **328** |

`NEED NOT` occurs only in REL-APP-187 and reproduces the explicit source wording extracted at REM-04-536.

---

# 5. Non-normative and provisional treatment

## 5.1 Model examples

REM-04R-02 verifies 134 example-only entries. EA-05-04 excludes them from ordinary catalogue generation and does not select example field names, values, vocabularies, schemas, actor categories or use cases as mandatory protocol content.

## 5.2 Open design questions

REM-04-793 through REM-04-804 preserve twelve unresolved questions covering:

1. authorisation standard;
2. grant storage;
3. purpose enforcement;
4. field-level access;
5. delegated keys;
6. cross-provider grants;
7. application trust registry;
8. material manifest change;
9. AI vocabulary;
10. legal terms;
11. public data access; and
12. installation identity.

Their exclusion from settled catalogue requirements is correct. The catalogue does not select or imply answers.

## 5.3 Provisional v0.1 decisions

REM-04-805 through REM-04-827 are represented by REL-APP-309 through REL-APP-325. Consolidation reduces twenty-three REM entries to seventeen requirements only where entries share normative strength and a compatible testable effect.

The catalogue preserves:

- explicit `PROVISIONAL v0.1` marking;
- `MUST`, `SHOULD` and `MAY` distinctions;
- the safety qualification for grant continuity during migration;
- OAuth compatibility as a preference rather than a mandate; and
- contractual and auditable purpose restrictions as an initially permitted option.

## 5.4 Model boundary

REM-04-831 remains an editorial transition. It introduces no Application and Permission requirement and imports no Relationship Model content.

---

# 6. Review notes

## 6.1 Consolidation and decomposition

The catalogue consolidates compatible REM entries only where their source strength, qualifications and independently testable effects remain explicit. It keeps different normative keywords separate, including the Section 69 migration requirements.

Compound source clauses are decomposed where positive, prohibitory or lifecycle effects require distinct testing or distinct normative keywords.

## 6.2 Compliance scenario

REL-APP-300 through REL-APP-308 retain recommendation-level strength. No Section 67 scenario step is promoted to `MUST` merely because an equivalent mandatory invariant exists elsewhere.

## 6.3 Core application principle

REL-APP-326 through REL-APP-328 preserve the Section 70 principle without selecting a token lifetime, renewal mechanism, grant representation or implementation structure.

---

# 7. Findings

No catalogue defect requiring remediation was identified.

The following matters are not catalogue defects but remain material founder decisions before canonical assembly:

- the twelve unresolved Section 68 design questions; and
- confirmation, amendment or explicit continued provisional adoption of the sixteen Section 69 v0.1 decisions represented by twenty-three REM entries and seventeen catalogue requirements.

---

# 8. Review verdict

EA-05-04 passes the completed subsystem-level editorial review.

Verification confirms:

- Sections 1–70 are fully covered;
- REM-04-001 through REM-04-831 are completely accounted for;
- REL-APP-001 through REL-APP-328 are continuous and unique;
- all 328 requirements contain the required catalogue fields;
- normative strength and material qualifications are preserved;
- example-only material remains non-normative;
- the Section 67 scenario remains recommendation-level;
- Section 68 remains unresolved;
- Section 69 remains visibly provisional; and
- Section 70 preserves temporary authority, limited authority and non-ownership.

EA-05R-04 is complete.

## Founder disposition

The founder approved the following carry-forward treatment:

- REM-04-793 through REM-04-804 remain explicit non-normative open design questions for later resolution;
- REL-APP-309 through REL-APP-325 remain **PROVISIONAL v0.1** requirements; and
- neither group prevents assembly of the reviewed catalogue as canonical v1.0, provided both statuses remain explicit.

The canonical catalogue must not present the Section 68 questions as resolved or remove the provisional marker from any Section 69 requirement without a later documented decision.

---

# 9. Completion checklist

- [x] All fifteen catalogue parts were reviewed.
- [x] All source sections were checked for coverage.
- [x] The complete REL-APP sequence was checked for continuity and uniqueness.
- [x] Required requirement fields were checked.
- [x] Operative normative keywords were checked against statements.
- [x] Duplicate normative statements were checked.
- [x] REM and authoritative-source traceability were checked.
- [x] Related-invariant treatment was checked.
- [x] Example-only entries remain non-normative.
- [x] Section 67 remains at `SHOULD` strength.
- [x] Section 68 questions remain unresolved.
- [x] Section 69 requirements remain `PROVISIONAL v0.1`.
- [x] REM-04-831 remains non-normative.
- [x] No Relationship Model requirement was imported.

---

# Document status

**Complete**
