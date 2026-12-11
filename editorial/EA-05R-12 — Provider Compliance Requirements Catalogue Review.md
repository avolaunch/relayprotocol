# EA-05R-12 — Provider Compliance Requirements Catalogue Review

**Editorial Programme:** EA-05R — Requirements Catalogue Review

**Subsystem:** Provider Compliance

**Review Target:** EA-05-12 Parts 1–25

**Status:** Complete

---

# 1. Purpose

This review evaluates the complete EA-05-12 Provider Compliance Requirements Catalogue for source coverage, verified REM traceability, identifier continuity, normative-strength preservation, requirement structure, terminology, duplication, invariant linkage, treatment of non-normative material, preservation of unresolved and provisional material, Provider replaceability, profile boundaries and readiness for canonical assembly.

The review introduces no protocol behaviour, answers no open design question, and removes or promotes no provisional marker.

---

# 2. Authoritative Review Corpus

The review used:

- `design-notes/12-provider-compliance-model.md`;
- `rem/REM-12 Part 1` through `rem/REM-12 Part 25`;
- `rem/REM-12R-01 — Provider Compliance Requirement Extraction Review.md`;
- `editorial/EA-03 Protocol Invariants.md`;
- `editorial/EA-04 Canonical Terminology Map.md`; and
- `editorial/EA-05-12 Part 1` through `editorial/EA-05-12 Part 25`.

The authoritative design note remains the sole normative source. The VERIFIED REM-12 review supplies the catalogue's immediate traceability controls without overriding the source.

---

# 3. Review Controls and Results

| Control | Result | Evidence |
|---|---|---|
| Source-section coverage | Pass | Sections 1–124 are represented across Parts 1–25 |
| REM coverage | Pass | All 251 REM entries are normatively represented or explicitly accounted for |
| Normative REM traceability | Pass | 247 unique catalogue requirements cite the 247 normative REM entries exactly once |
| REL-PRV continuity | Pass | `REL-PRV-001` through `REL-PRV-247` are continuous and unique |
| Zero-requirement part accounting | Pass | Parts 22–24 allocate no catalogue identifier and retain examples and unresolved questions |
| Required requirement fields | Pass | All 247 requirements contain title, level, normative keyword, statement, rationale, source and related invariants |
| Normative keyword use | Pass | Every declared operative keyword is explicitly emphasised in its statement |
| Duplicate identifiers, titles and statements | Pass | No duplicate identifier, title or identical normative statement remains |
| Authoritative traceability | Pass | Every requirement cites one REM-12 entry and the authoritative design note |
| Canonical terminology | Pass | No competing Provider, Identity, Repository, export, migration, Application, Event or Blob definition was introduced |
| Related-invariant treatment | Pass | All 878 CI citations resolve to identifiers present in EA-03 |
| Non-normative treatment | Pass | Seven non-compliant examples and the Provider Alpha compliance scenario remain non-normative |
| Open-question preservation | Pass | All thirteen Sections 110–122 questions remain unresolved and unnumbered |
| Provisional-status preservation | Pass | `REL-PRV-106` and `REL-PRV-226–246` retain explicit provisional markers |
| Required-operation coverage | Pass | All thirty-six Full Relay Provider operations remain represented |
| Provider-invariant coverage | Pass | All twenty Provider invariants remain individually traceable |
| Profile-boundary treatment | Pass | Full and specialised profiles remain distinct without invented certification thresholds |
| Final-principle preservation | Pass | `REL-PRV-247` preserves lawful operation while prohibiting technical indispensability |
| Model-boundary treatment | Pass | The Application and Client Compliance handoff imports no Model 13 requirement |
| MASTER_INDEX preservation | Pass | Blob SHA remains `139640fc15f3da4be1715c922595586f38b6035e` |

---

# 4. Coverage and Sequence Verification

| Catalogue parts | Source sections | REM range | REL-PRV range | Requirement count |
|---:|---:|---:|---:|---:|
| 1–5 | 1–25 | REM-12-001–070 | REL-PRV-001–066 | 66 |
| 6–10 | 26–50 | REM-12-071–121 | REL-PRV-067–117 | 51 |
| 11–15 | 51–75 | REM-12-122–169 | REL-PRV-118–165 | 48 |
| 16–20 | 76–100 | REM-12-170–209 | REL-PRV-166–205 | 40 |
| 21–25 | 101–124 | REM-12-210–251 | REL-PRV-206–247 | 42 |
| **Total** | **1–124** | **REM-12-001–251** | **REL-PRV-001–247** | **247** |

The 247 catalogue requirements correspond exactly to the 251 REM entries after excluding the four explicitly non-requirement evidence entries `REM-12-009`, `REM-12-024`, `REM-12-025` and `REM-12-034`.

Identifier scanning confirms no gap, duplicate, reassignment or out-of-order transition across part boundaries. Parts 22–24 correctly hold the next identifier at `REL-PRV-226` until Part 25.

## 4.1 Normative-Keyword Distribution

| Keyword | Requirements |
|---|---:|
| MUST | 120 |
| MUST NOT | 66 |
| SHOULD | 35 |
| SHOULD NOT | 3 |
| MAY | 19 |
| MUST NOT / MUST | 2 |
| MUST / MAY | 1 |
| MUST NOT / MAY | 1 |
| **Total** | **247** |

Every compound declaration preserves all operative source effects in its statement.

---

# 5. Non-Normative, Unresolved and Provisional Treatment

## 5.1 Non-Normative Material

The catalogue does not promote illustrative or non-compliant material into ordinary requirements. Seven non-compliant examples remain examples:

- download-only portability;
- Provider-owned Identity;
- proprietary-Record loss;
- first-party lock-in;
- hidden AI processing;
- migration without cutover integrity; and
- unverifiable export.

The Provider Alpha compliance scenario also remains a non-normative end-to-end fixture. Literal actors, Providers, Identifiers, Record URIs, durations, sequence details and example values acquire no unsupported normative force.

## 5.2 Open Design Questions

All thirteen Sections 110–122 questions remain unresolved and outside requirement numbering:

1. minimum compliance profile;
2. mandatory recovery independence;
3. export timing;
4. migration pricing;
5. Event retention;
6. Commit and Tombstone history retention;
7. private encryption and key portability;
8. Provider transparency metrics;
9. certification governance;
10. legitimate first-party advantages;
11. suspension portability;
12. jurisdiction disclosure; and
13. long-term source-code requirements.

No threshold, price rule, retention duration, encryption scheme, metric, certifier, jurisdiction vocabulary or permanent source-code rule is invented.

The provisional Relay v0.1 open-source position remains separately traceable at `REL-PRV-245` without resolving the long-term question.

## 5.3 Provisional v0.1 Decisions

Twenty-two requirements remain visibly provisional:

- `REL-PRV-106`, sourced from `REM-12-110`, for provisional Event capabilities; and
- `REL-PRV-226` through `REL-PRV-246`, sourced from `REM-12-230–250`, for the twenty-one Section 123 decisions.

No provisional entry is presented as permanent settled design. `REL-PRV-247` is the non-provisional Section 124 core Provider principle.

---

# 6. Findings and Remediation Status

The review found no catalogue defect requiring remediation.

The cross-file audit found:

- 25 expected catalogue files and no duplicate Part 25;
- 247 requirement blocks;
- no missing or duplicate REL-PRV identifier;
- no missing, duplicate or unexpected normative REM source;
- no missing required field;
- no malformed title or level transition;
- no duplicate title or identical statement;
- no declared keyword absent from the corresponding statement;
- no unresolved CI reference; and
- no requirement without related-invariant treatment.

No remediation commit is required.

---

# 7. Review Notes

## 7.1 Provider Replaceability and Identity Authority

Provider operation, hosting, policy, tokens and technical possession do not create Identity ownership or portable authority. Relay Identifiers, Controller authority and recovery paths remain Provider-independent.

## 7.2 Repository, Export and Migration

Canonical Repository state remains bound to authorised Commits and Repository Heads. Export remains complete, documented and independently verifiable, but is not confused with operational migration. Migration preserves source and destination duties, cutover integrity, continuity, receipts and lawful limitations.

## 7.3 Applications, Events and Blobs

First-party Applications remain subject to the Permission Model, third-party access remains interface-bound, and revocation does not create unsupported deletion effects. Event delivery, resumption, gap recovery and Blob access remain bounded by authorisation, integrity and migration state.

## 7.4 Security, Privacy and Operations

Transport, keys, least privilege, auditability, incident response, minimisation, retention, recovery, shutdown and disappearance resilience retain their source strength and qualifications. Lawful Provider policy and suspension do not become protocol authority or Identity termination.

## 7.5 Profiles, Conformance and Source Code

Full and specialised profiles remain distinct. Conformance claims identify their tested profile and level; higher labels require independent verification. Detailed certification and time-based thresholds remain assigned to the Conformance Testing Model. Closed-source implementation remains provisionally permitted while formats remain open and behaviour interoperable.

## 7.6 Core Provider Principle

`REL-PRV-247` retains the complete balance: a Provider may charge for operation, security and support and may enforce lawful hosting rules, but must not make itself technically indispensable to the Identity it serves.

---

# 8. Review Verdict

EA-05-12 passes the completed subsystem-level editorial review.

Verification confirms:

- Sections 1–124 are fully covered;
- all 251 REM entries are accounted for;
- all 247 normative REM entries map exactly once to `REL-PRV-001–247`;
- all 247 requirements contain the required catalogue fields;
- every declared operative keyword appears explicitly in its statement;
- no duplicate identifier, title or identical normative statement remains;
- every requirement cites verified REM evidence and the authoritative design note;
- all 878 CI citations resolve in EA-03;
- all seven non-compliant examples and the Provider Alpha scenario remain non-normative;
- all thirteen open questions remain unresolved;
- all twenty-two provisional requirements remain visibly provisional;
- all thirty-six required operations and twenty Provider invariants remain represented;
- Parts 22–24 correctly preserve zero-requirement source accounting;
- profile, Provider-replaceability and Identity-authority boundaries remain intact; and
- the Application and Client Compliance handoff imports no later-model requirement.

EA-05R-12 is complete and EA-05-12 is ready for canonical assembly.

---

# 9. Completion Checklist

- [x] All twenty-five catalogue parts were reviewed.
- [x] All source sections were checked for coverage.
- [x] `REL-PRV-001` through `REL-PRV-247` were checked for continuity and uniqueness.
- [x] All required requirement fields were checked.
- [x] Declared normative keywords were checked against statement emphasis.
- [x] Duplicate identifiers, titles and normative statements were checked.
- [x] REM and authoritative-source traceability were checked.
- [x] Related-invariant identifiers were validated against EA-03.
- [x] Parts 22–24 retain explicit zero-requirement accounting.
- [x] Seven non-compliant examples and the Provider Alpha scenario remain non-normative.
- [x] All thirteen open questions remain unresolved.
- [x] All twenty-two provisional requirements retain provisional markers.
- [x] All thirty-six required operations and twenty Provider invariants remain represented.
- [x] The Application and Client Compliance handoff remains non-normative.
- [x] MASTER_INDEX.md remained unchanged.

---

# Document Status

**Complete**
