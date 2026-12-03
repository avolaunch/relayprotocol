# EA-05R-06 — Migration and Portability Requirements Catalogue Review

**Editorial Programme:** EA-05R — Requirements Catalogue Review

**Subsystem:** Migration and Portability

**Review Target:** EA-05-06 Parts 1–43

**Status:** Complete

---

# 1. Purpose

This review evaluates the complete EA-05-06 Migration and Portability Requirements Catalogue for source coverage, REM traceability, identifier continuity, normative-strength preservation, requirement structure, terminology, duplication, invariant linkage, treatment of non-normative material, preservation of unresolved and provisional material, and readiness for canonical assembly.

The review introduces no protocol behaviour, does not answer the Section 87 open questions and does not remove any provisional marker.

---

# 2. Authoritative review corpus

The review used:

- `design-notes/06-migration-and-portability-model.md`;
- `rem/REM-06 Part 1` through `rem/REM-06 Part 18`;
- `rem/REM-06R-01 — Migration and Portability Requirement Extraction Review.md`;
- `rem/REM-06R-02 — Migration and Portability Requirement Extraction Remediation Verification.md`;
- `editorial/EA-03 Protocol Invariants.md`;
- `editorial/EA-04 Canonical Terminology Map.md`; and
- `editorial/EA-05-06 Part 1` through `editorial/EA-05-06 Part 43`.

The authoritative design source remains `design-notes/06-migration-and-portability-model.md`. The REM extraction and its verified remediations provide the catalogue's immediate traceability layer without overriding the design source.

---

# 3. Review controls and results

| Control | Result | Evidence |
|---|---|---|
| Source-section coverage | Pass | Sections 1–89 are represented across Parts 1–43 |
| REM coverage | Pass | REM-06-001 through REM-06-604 are normatively represented or explicitly accounted for |
| REL-MIG continuity | Pass | REL-MIG-001 through REL-MIG-529 are continuous and unique |
| Required requirement fields | Pass | All 529 requirements contain title, level, normative keyword, statement, rationale, source and related-invariant treatment |
| Normative keyword use | Pass after remediation | Every declared keyword is explicitly emphasised in its statement; REL-MIG-529 now declares both source-defined operative keywords |
| Duplicate identifiers and statements | Pass | No duplicate identifier, title or identical normative statement was found |
| Authoritative traceability | Pass | Every catalogue requirement cites one or more REM-06 entries and the authoritative design note |
| Canonical terminology | Pass | No competing protocol definition or unsupported replacement vocabulary was introduced |
| Related-invariant treatment | Pass | Every requirement contains invariant treatment and every cited CI/AI identifier exists in EA-03 |
| Non-normative treatment | Pass | Example and scenario material is accounted for without ordinary REL-MIG generation |
| Compliance-scenario strength | Pass | REL-MIG-523 retains Section 85 `SHOULD` strength; the Alice details remain non-normative |
| Open-question preservation | Pass | REM-06-574 through REM-06-585 remain unresolved and generate no REL-MIG identifier |
| Provisional-status preservation | Pass | All provisional requirements remain visibly marked; non-modal Section 88 assumptions remain unnumbered |
| Verified REM remediation | Pass | The maximum-one-writer exception and provisional disclosure `MUST` remain preserved downstream |
| Model-boundary treatment | Pass | The Section 89 hand-off introduces no Commit and Verification Model requirement |

---

# 4. Coverage and sequence verification

| Catalogue parts | Source sections | REM range | REL-MIG range | Requirement count |
|---:|---:|---:|---:|---:|
| 1–10 | 1–28 | REM-06-001–213 | REL-MIG-001–190 | 190 |
| 11–20 | 29–49 | REM-06-214–318 | REL-MIG-191–285 | 95 |
| 21–30 | 50–68 | REM-06-319–440 | REL-MIG-286–399 | 114 |
| 31–40 | 69–83 | REM-06-441–555 | REL-MIG-400–507 | 108 |
| 41–43 | 84–89 | REM-06-556–604 | REL-MIG-508–529 | 22 |
| **Total** | **1–89** | **REM-06-001–604** | **REL-MIG-001–529** | **529** |

Identifier scanning confirms no gap, duplicate, reassignment or out-of-order transition across part boundaries.

## 4.1 Normative-keyword distribution

| Keyword | Requirements |
|---|---:|
| MUST | 201 |
| MUST NOT | 64 |
| SHOULD | 162 |
| SHOULD NOT | 8 |
| MAY | 93 |
| MAY / MUST | 1 |
| **Total** | **529** |

The compound declaration occurs only at REL-MIG-529 and preserves both effects in the source's final Provider-replaceability principle.

---

# 5. Non-normative, unresolved and provisional treatment

## 5.1 Examples and compliance scenarios

Illustrative migration reasons, replica and mirror roles, retention reasons, checkpoints and worked scenarios remain traceable without being promoted into independent conformance obligations.

In particular:

- REM-06-572 preserves the basic Alice scenario as non-normative;
- REM-06-573 preserves the emergency restore scenario as non-normative; and
- concrete Providers, Repository Heads, record identifiers and application details generate no protocol requirement.

REL-MIG-523 represents only the source's recommendation that a basic implementation should pass the Section 85 test.

## 5.2 Open design questions

REM-06-574 through REM-06-585 preserve all twelve Section 87 questions. They remain unresolved, individually traceable and outside REL-MIG numbering. The catalogue does not select a publication mechanism, recovery authority set, grant-portability rule, redirect duration, encryption-key transfer method, blob-cutover rule, dual-provider protocol, backup mandate, split-brain authority rule, jurisdiction representation, service-unbundling schedule or transfer-cost rule.

## 5.3 Provisional requirements

The catalogue visibly preserves provisional status at:

- REL-MIG-052 and REL-MIG-053;
- REL-MIG-199 and REL-MIG-200;
- REL-MIG-404 and REL-MIG-409;
- REL-MIG-507; and
- REL-MIG-524 through REL-MIG-528.

For Section 88, REM-06-586 through REM-06-594, REM-06-597 and REM-06-599 through REM-06-601 remain unnumbered because the source assigns no explicit RFC 2119 strength. The explicit modal decisions at REM-06-595, REM-06-596, REM-06-598, REM-06-602 and REM-06-603 generate REL-MIG-524 through REL-MIG-528 with their `MAY` or `MUST` strength and provisional markers intact.

## 5.4 Verified extraction remediations

The catalogue retains both REM-06 review corrections:

- REL-MIG-514 prohibits more than one canonical writer after cutover while preserving the explicit multi-provider-protocol exception from REM-06-562; and
- REL-MIG-527 retains the mandatory disclosure strength and provisional status of REM-06-602.

---

# 6. Finding

## EA-05R-06-F01 — Incomplete compound-keyword declaration

**Severity:** Low

**Affected scope:** EA-05-06 Part 43, REL-MIG-529.

REL-MIG-529's statement correctly used both **MAY** and **MUST**, preserving the final source principle that a Provider may operate a person's digital continuity but must remain replaceable. Its Normative Keyword field declared only `MUST`.

The controlling mandatory constraint was not weakened, but the incomplete declaration did not follow the established compound-keyword convention and could cause automated extraction to omit the source-defined permission.

### Required remediation

- Declare `MAY / MUST` in the Normative Keyword field.
- Preserve the statement, title, level, rationale, source, invariant links, identifier and source strength.
- Make no unrelated change to Part 43.

### Resolution

**Resolved.** REL-MIG-529 now declares `MAY / MUST`. Its statement continues to use both operative keywords explicitly. No identifier, wording, source reference, rationale, qualification, invariant link or normative effect changed.

Remediation commit: `4ebde4564c1079e6708926647087d7862e6873ef`.

---

# 7. Review notes

## 7.1 Consolidation and polarity

REM-06-017 and REM-06-025 use prohibitory claim boundaries that are represented by positive constitutional requirements at REL-MIG-012 and REL-MIG-013. The resulting statements preserve the same operational tests without weakening the source or creating permission to make the prohibited claim.

REM-06-027 contributes to both stable identifier continuity and Provider replacement without identity replacement. This is deliberate decomposition of distinct testable effects, not duplicate requirement generation.

## 7.2 Migration invariants

REL-MIG-508 through REL-MIG-522 preserve all fifteen Section 84 invariants. The single-writer rule remains mandatory and retains its explicit exception for a future defined multi-provider protocol.

## 7.3 Required v0.1 operations

REL-MIG-479 through REL-MIG-506 preserve the twenty-eight mandatory Section 83 operations. REL-MIG-507 separately preserves the provisional permission to defer advanced partial-service migration from the first reference implementation.

## 7.4 Final principle and model boundary

REL-MIG-529 preserves the complete Section 89 Provider-replaceability principle. The source's editorial hand-off to the Commit and Verification Model remains a boundary note and imports no later-model requirement.

---

# 8. Review verdict

EA-05-06 passes the completed subsystem-level editorial review.

Verification confirms:

- Sections 1–89 are fully covered;
- REM-06-001 through REM-06-604 are completely accounted for;
- REL-MIG-001 through REL-MIG-529 are continuous and unique;
- all 529 requirements contain the required catalogue fields;
- operative keywords, negative forms and the one compound declaration follow established formatting;
- normative strength and material qualifications are preserved;
- no identical normative statement or duplicate title remains;
- every cited invariant identifier is valid;
- non-normative scenarios remain non-normative;
- the twelve Section 87 questions remain unresolved;
- provisional decisions remain visibly provisional;
- the REM-06 remediation controls remain intact; and
- the Section 89 model boundary remains intact.

EA-05R-06 is complete and EA-05-06 is ready for canonical assembly. Canonical assembly must preserve all unresolved-question accounting and provisional markers and must not present either category as settled permanent design.

---

# 9. Completion checklist

- [x] All forty-three catalogue parts were reviewed.
- [x] All source sections were checked for coverage.
- [x] REL-MIG-001 through REL-MIG-529 were checked for continuity and uniqueness.
- [x] All required requirement fields were checked.
- [x] Declared normative keywords were checked against statement emphasis.
- [x] Duplicate identifiers, titles and normative statements were checked.
- [x] REM and authoritative-source traceability were checked.
- [x] Related-invariant identifiers were validated against EA-03.
- [x] Non-normative examples and scenarios remain non-normative.
- [x] Section 85 remains at `SHOULD` strength.
- [x] Section 87 questions remain unresolved.
- [x] Section 88 provisional treatment remains explicit.
- [x] The REM-06 remediation controls remain preserved.
- [x] REL-MIG-529 uses the compound `MAY / MUST` declaration.
- [x] No Commit and Verification Model requirement was imported.

---

# Document status

**Complete**
