# EA-05R-13 — Application and Client Compliance Requirements Catalogue Review

**Editorial Programme:** EA-05R — Requirements Catalogue Review

**Subsystem:** Application and Client Compliance

**Review Target:** EA-05-13 Parts 1–25

**Status:** Complete

---

# 1. Purpose

This review evaluates the complete EA-05-13 Application and Client Compliance Requirements Catalogue for source coverage, verified REM traceability, identifier continuity, normative-strength preservation, requirement structure, terminology, duplication, invariant linkage, treatment of non-normative material, preservation of unresolved and provisional material, Application replaceability, Client authority, profile boundaries and readiness for canonical assembly.

The review introduces no protocol behaviour, answers no open design question, and removes or promotes no provisional marker.

---

# 2. Authoritative Review Corpus

The review used:

- `design-notes/13-application-and-client-compliance-model.md`;
- `rem/REM-13 Part 1` through `rem/REM-13 Part 25`;
- `rem/REM-13R-01 — Application and Client Compliance Requirement Extraction Review.md`;
- `editorial/EA-03 Protocol Invariants.md`;
- `editorial/EA-04 Canonical Terminology Map.md`; and
- `editorial/EA-05-13 Part 1` through `editorial/EA-05-13 Part 25`.

The authoritative design note remains the sole normative source. The VERIFIED REM-13 review supplies the catalogue's immediate traceability controls without overriding the source.

---

# 3. Review Controls and Results

| Control | Result | Evidence |
|---|---|---|
| Source-section coverage | Pass | Sections 1–124 are represented across Parts 1–25 |
| REM coverage | Pass | All 288 REM entries are normatively represented or explicitly accounted for |
| Normative REM traceability | Pass | 262 unique catalogue requirements cite the 262 normative REM entries exactly once |
| REL-CLI continuity | Pass | `REL-CLI-001` through `REL-CLI-262` are continuous and unique |
| Zero-requirement part accounting | Pass | Parts 22–24 allocate no catalogue identifier and retain examples and unresolved questions |
| Required requirement fields | Pass | All 262 requirements contain title, level, normative keyword, statement, rationale, source and related invariants |
| Normative keyword use | Pass | Every declared operative keyword is explicitly emphasised in its statement |
| Duplicate identifiers, titles and statements | Pass | No duplicate identifier, title or identical normative statement remains |
| Authoritative traceability | Pass | Every requirement cites one REM-13 entry and the authoritative design note |
| Canonical terminology | Pass | No competing Application, Client, Identity, Record, Repository, Permission, Event or Schema definition was introduced |
| Related-invariant treatment | Pass | All 786 CI citations resolve to identifiers present in EA-03 |
| Non-normative treatment | Pass | All 26 explicitly non-normative REM entries remain outside requirement numbering and are accounted for |
| Open-question preservation | Pass | All ten Sections 111–120 questions remain unresolved and unnumbered |
| Provisional-status preservation | Pass | `REL-CLI-241–261` retain explicit `Provisional — Relay v0.1` markers |
| Application-invariant coverage | Pass | All twenty Section 101 Application invariants remain individually traceable |
| Profile-boundary treatment | Pass | Compliance profiles remain distinct without invented certification thresholds |
| Final-principle preservation | Pass | `REL-CLI-262` preserves experience freedom without surrender of identity, Records, Relationships or continuity |
| Model-boundary treatment | Pass | The Conformance Testing handoff imports no Model 14 requirement |
| MASTER_INDEX preservation | Pass | Blob SHA remains `139640fc15f3da4be1715c922595586f38b6035e` |

---

# 4. Coverage and Sequence Verification

| Catalogue parts | Source sections | REM range | REL-CLI range | Requirement count |
|---:|---:|---:|---:|---:|
| 1–5 | 1–25 | REM-13-001–079 | REL-CLI-001–074 | 74 |
| 6–10 | 26–50 | REM-13-080–140 | REL-CLI-075–130 | 56 |
| 11–15 | 51–75 | REM-13-141–189 | REL-CLI-131–177 | 47 |
| 16–20 | 76–100 | REM-13-190–237 | REL-CLI-178–220 | 43 |
| 21–25 | 101–124 | REM-13-238–288 | REL-CLI-221–262 | 42 |
| **Total** | **1–124** | **REM-13-001–288** | **REL-CLI-001–262** | **262** |

The 262 catalogue requirements correspond exactly to the 288 REM entries after excluding the 26 explicitly non-normative entries.

Identifier scanning confirms no gap, duplicate, reassignment or out-of-order transition across part boundaries. Parts 22–24 correctly hold the next identifier at `REL-CLI-241` until Part 25.

## 4.1 Normative-Keyword Distribution

| Keyword | Requirements |
|---|---:|
| MUST | 91 |
| MUST NOT | 81 |
| SHOULD | 41 |
| SHOULD NOT | 9 |
| MAY | 31 |
| MAY / MUST NOT | 5 |
| MUST / MUST NOT | 3 |
| MUST NOT / MUST | 1 |
| **Total** | **262** |

Every compound declaration preserves all operative source effects in its statement.

## 4.2 Requirement-Level Distribution

| Level | Requirements |
|---|---:|
| Constitutional | 99 |
| Operational | 87 |
| Conformance | 49 |
| Architectural | 27 |
| **Total** | **262** |

---

# 5. Non-Normative, Unresolved and Provisional Treatment

## 5.1 Non-Normative Material

All 26 explicitly non-normative REM entries remain outside ordinary requirement numbering and are accounted for in their source parts. They include illustrative options and scenarios, non-compliant examples and explanatory material. Literal actors, Applications, Providers, identifiers, values and example outcomes acquire no unsupported normative force.

Part 22 preserves five non-compliant examples—hidden training, false save status, revocation retaliation, proprietary identity substitution and hidden non-portable collaboration—without allocating a `REL-CLI` identifier.

## 5.2 Open Design Questions

All ten Sections 111–120 questions remain unresolved and outside requirement numbering:

1. canonical completeness threshold;
2. non-portable feature vocabulary;
3. common rich-editing Schemas;
4. client-side encryption interoperability;
5. Application Identity requirements for command-line and local open-source Clients;
6. local-first authority;
7. Application certification;
8. proprietary canonical Blob formats;
9. derived profiling consent; and
10. continuous AI Agent autonomy.

No completeness metric, vocabulary, collaborative Schema, encryption mechanism, registration exception, authority hierarchy, certification mapping, export minimum, consent threshold or autonomy safeguard is invented.

## 5.3 Provisional v0.1 Decisions

Twenty-one requirements remain visibly provisional:

- `REL-CLI-241` through `REL-CLI-261`, sourced from `REM-13-267–287`.

Each Statement retains the literal `Provisional — Relay v0.1` marker. No provisional entry is presented as permanent settled design. `REL-CLI-262`, sourced from `REM-13-288`, remains the non-provisional core Application continuity principle.

---

# 6. Findings and Remediation Status

The review found no catalogue defect requiring remediation.

The cross-file audit found:

- 25 expected catalogue files and no duplicate part;
- 262 requirement blocks;
- no missing or duplicate `REL-CLI` identifier;
- no missing, duplicate or unexpected normative REM source;
- exact Statement equality with all 262 normative REM requirements;
- no missing required field;
- no duplicate title or identical normative statement;
- no declared keyword absent from the corresponding statement;
- no unresolved CI reference;
- 26 non-normative REM entries excluded from numbering;
- ten unresolved questions preserved without identifiers; and
- all 21 provisional markers preserved.

No remediation commit is required.

---

# 7. Review Notes

## 7.1 Application Replaceability and Canonical Authority

Applications may own interfaces, workflows and proprietary experience design, but access does not create ownership of Relay Identity, canonical Records or Relationships. Application-local state, drafts, caches and derived data remain distinguishable from Repository-accepted canonical state.

## 7.2 Permissions, Automation and AI

Permission scope, purpose, duration and revocation retain their source strength. Background Automation requires explicit authority and attributable actions. AI inference, embedding, fine-tuning, evaluation, training and human review remain distinct purposes, with external processing and retention accurately disclosed.

## 7.3 Portability, Import, Export and Disappearance

Stable Relay identifiers remain canonical references. Import provenance and verification, faithful export, non-portable-state disclosure, Application replacement and disappearance continuity retain their qualifications. Feature portability is not made universal, but classification must remain honest.

## 7.4 Events, Conflicts and Synchronisation

Event delivery remains a notification mechanism rather than canonical truth. Idempotent processing, gap detection, canonical resynchronisation and conflict-safe writes remain represented without importing Event Model wire details.

## 7.5 Security, Privacy and Moderation

Credential handling, installation isolation, minimisation, onward sharing, incident response, presentation integrity, shutdown and moderation boundaries preserve their source constraints. Application moderation does not replace Repository validity.

## 7.6 Core Application Principle

`REL-CLI-262` retains the complete balance: an Application may build any experience, workflow, algorithm or interface, but must not require surrender of identity, Records, Relationships or continuity in exchange for use.

---

# 8. Review Verdict

EA-05-13 passes the completed subsystem-level editorial review.

Verification confirms:

- Sections 1–124 are fully covered;
- all 288 REM entries are accounted for;
- all 262 normative REM entries map exactly once to `REL-CLI-001–262`;
- all 262 Statements equal their normative REM source text;
- every requirement contains the required catalogue fields;
- every declared operative keyword appears explicitly in its statement;
- no duplicate identifier, title or identical normative statement remains;
- all 786 CI citations resolve in EA-03;
- all 26 non-normative REM entries remain outside unsupported normative promotion;
- all ten open questions remain unresolved;
- all 21 provisional requirements remain visibly provisional;
- all twenty Application invariants remain represented;
- Parts 22–24 correctly preserve zero-requirement source accounting;
- Application replaceability, canonical authority and Client-purpose boundaries remain intact; and
- the Conformance Testing handoff imports no later-model requirement.

EA-05R-13 is complete and EA-05-13 is ready for canonical assembly.

---

# 9. Completion Checklist

- [x] All twenty-five catalogue parts were reviewed.
- [x] All source sections were checked for coverage.
- [x] `REL-CLI-001` through `REL-CLI-262` were checked for continuity and uniqueness.
- [x] All required requirement fields were checked.
- [x] Declared normative keywords were checked against statement emphasis.
- [x] Duplicate identifiers, titles and normative statements were checked.
- [x] REM and authoritative-source traceability were checked.
- [x] Related-invariant identifiers were validated against EA-03.
- [x] Parts 22–24 retain explicit zero-requirement accounting.
- [x] All 26 explicitly non-normative REM entries remain outside requirement numbering.
- [x] All ten open questions remain unresolved.
- [x] All 21 provisional requirements retain provisional markers.
- [x] All twenty Application invariants remain individually traceable.
- [x] The Conformance Testing handoff remains non-normative.
- [x] MASTER_INDEX.md remained unchanged.

---

# Document Status

**Complete**
