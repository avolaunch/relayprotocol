# EA-05R-05 — Relationship Requirements Catalogue Review

**Editorial Programme:** EA-05R — Requirements Catalogue Review

**Subsystem:** Relationship

**Review Target:** EA-05-05 Parts 1–27

**Status:** Complete

---

# 1. Purpose

This review evaluates the complete EA-05-05 Relationship Requirements Catalogue for source coverage, REM traceability, identifier continuity, normative-strength preservation, requirement structure, terminology, duplication, invariant linkage, treatment of non-normative material and readiness for canonical assembly.

The review introduces no protocol behaviour and does not resolve the Section 58 open design questions or remove the provisional status of Section 59.

---

# 2. Authoritative review corpus

The review used:

- `design-notes/05-relationship-model.md`;
- `rem/REM-05 Part 1` through `rem/REM-05 Part 12`;
- `rem/REM-05R-01 — Relationship Requirement Extraction Review.md`;
- `rem/REM-05R-02 — Relationship Requirement Remediation Verification.md`;
- `editorial/EA-03 Protocol Invariants.md`;
- `editorial/EA-04 Canonical Terminology Map.md`; and
- `editorial/EA-05-05 Part 1` through `editorial/EA-05-05 Part 27`.

The authoritative design source remains `design-notes/05-relationship-model.md`.

---

# 3. Review controls and results

| Control | Result | Evidence |
|---|---|---|
| Source-section coverage | Pass | Sections 1–60 are represented across Parts 1–27 |
| REM coverage | Pass | REM-05-001 through REM-05-673 are represented or explicitly accounted for |
| REL-REL continuity | Pass | REL-REL-001 through REL-REL-432 are continuous and unique |
| Required requirement fields | Pass | All 432 requirements contain title, level, normative keyword, statement, rationale, source and related-invariant treatment |
| Duplicate statements | Pass | No identical normative statement appears under more than one REL-REL identifier |
| Authoritative traceability | Pass | Every catalogue requirement cites REM-05 and the authoritative design-note section |
| Later-section leakage | Pass | No requirement is sourced to a section later than its catalogue-part scope |
| Canonical terminology | Pass | No unsupported replacement definition or physical vocabulary was introduced |
| Related-invariant treatment | Pass | Every requirement contains explicit invariant treatment |
| Example treatment | Pass | REM-05-291 through REM-05-295 remain non-normative and generate no REL-REL identifiers |
| Compliance-scenario strength | Pass | Section 57 remains at scenario-level SHOULD or SHOULD NOT strength |
| Open-question preservation | Pass | REM-05-636 through REM-05-645 remain unresolved and generate no REL-REL identifiers |
| Provisional-status preservation | Pass | REL-REL-416 through REL-REL-431 remain visibly marked PROVISIONAL v0.1 |
| Model-boundary treatment | Pass | REM-05-673 generates no Relationship requirement |
| Statement keyword formatting | Pass after remediation | REL-REL-400 and REL-REL-409 now use and bold their complete declared negative keywords |

---

# 4. Finding

## EA-05R-05-F01 — Incomplete negative-keyword emphasis

**Severity:** Low

**Affected scope:**

- EA-05-05 Part 24, REL-REL-400;
- EA-05-05 Part 25, REL-REL-409.

REL-REL-400 declares `MUST NOT`, but its statement bolds only `MUST` within a “Neither...” construction.

REL-REL-409 declares `SHOULD NOT`, but its statement bolds only `SHOULD` within a “neither...” construction.

The statements preserve the intended negative semantics in ordinary English, but their operative normative keyword does not follow the catalogue's established explicit formatting and is less suitable for automated conformance extraction.

### Required remediation

- Express REL-REL-400 using the explicit operative keyword **MUST NOT**.
- Express REL-REL-409 using the explicit operative keyword **SHOULD NOT**.
- Preserve the affected actors, qualifications, source strength, rationale, traceability and identifiers.
- Make no unrelated changes to Parts 24 or 25.

### Resolution

**Resolved.** REL-REL-400 now uses the explicit operative keyword **MUST NOT**, and REL-REL-409 now uses the explicit operative keyword **SHOULD NOT**. The remediation changed no identifier, source reference, rationale, scope, qualification or normative strength.

---

# 5. Non-defect review notes

## 5.1 Compound normative keyword

REL-REL-078 declares `MUST / MUST NOT` and uses both keywords explicitly. It preserves one source-defined unilateral-relationship rule: Source authorisation is required while Target approval is not required unless the schema adds an approval condition. The combined treatment is accepted because both effects and the exception remain explicit and traceable.

## 5.2 Compact formatting in Part 23

Part 23 uses more compact Markdown spacing than adjacent parts. All required headings and fields remain present and machine-identifiable. This is a presentation difference, not a substantive catalogue defect.

## 5.3 Special-status material

The verified special-status boundaries remain intact:

- REM-05-291 through REM-05-295 are non-normative model examples;
- REM-05-636 through REM-05-645 are unresolved, non-normative open design issues;
- REM-05-646 through REM-05-671 remain PROVISIONAL v0.1; and
- REM-05-673 remains a non-normative model-boundary note.

---

# 6. Review verdict

EA-05-05 passes the completed subsystem-level editorial review.

Focused verification confirms:

- REL-REL-001 through REL-REL-432 remain continuous and unique;
- all operative normative keywords now follow the established statement formatting;
- REM-05-001 through REM-05-673 remain completely accounted for;
- Section 57 remains recommendation-level;
- Section 58 remains non-normative and unresolved;
- Section 59 remains visibly PROVISIONAL v0.1; and
- REM-05-673 remains a non-normative model-boundary note.

EA-05R-05 is complete.

## Founder disposition

The founder approved the following carry-forward treatment:

- REM-05-636 through REM-05-645 remain explicit non-normative open design questions for later resolution;
- REL-REL-416 through REL-REL-431 remain **PROVISIONAL v0.1** requirements; and
- neither group prevents assembly of the reviewed catalogue as canonical v1.0, provided both statuses remain explicit.

The canonical catalogue must not present the Section 58 questions as resolved or remove the provisional marker from any Section 59 requirement without a later documented decision.

---

# 7. Remediation verification checklist

- [x] REL-REL-400 uses the explicit operative keyword **MUST NOT**.
- [x] REL-REL-409 uses the explicit operative keyword **SHOULD NOT**.
- [x] No affected statement changes source strength or scope.
- [x] REL-REL-001 through REL-REL-432 remain continuous and unique.
- [x] REM-05-001 through REM-05-673 remain completely accounted for.
- [x] Section 57 remains recommendation-level.
- [x] Section 58 remains non-normative and unresolved.
- [x] Section 59 remains PROVISIONAL v0.1.
- [x] REM-05-673 remains non-normative.

---

# Document status

**Complete**
