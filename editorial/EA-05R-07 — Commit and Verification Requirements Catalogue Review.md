# EA-05R-07 — Commit and Verification Requirements Catalogue Review

**Editorial Programme:** EA-05R — Requirements Catalogue Review

**Subsystem:** Commit and Verification

**Review Target:** EA-05-07 Parts 1–66

**Status:** Complete

---

# 1. Purpose

This review evaluates the complete EA-05-07 Commit and Verification Requirements Catalogue for source coverage, REM traceability, identifier continuity, normative-strength preservation, requirement structure, terminology, duplication, invariant linkage, treatment of non-normative material, preservation of unresolved and provisional material, and readiness for canonical assembly.

The review introduces no protocol behaviour, does not answer the Section 87 open questions, does not resolve the encrypted-Blob identity question and does not remove any provisional marker.

---

# 2. Authoritative review corpus

The review used:

- `design-notes/07-commit-and-verification-model.md`;
- `rem/REM-07 Part 1` through `rem/REM-07 Part 18`;
- `rem/REM-07R-01 — Commit and Verification Requirement Extraction Review.md`;
- `editorial/EA-03 Protocol Invariants.md`;
- `editorial/EA-04 Canonical Terminology Map.md`; and
- `editorial/EA-05-07 Part 1` through `editorial/EA-05-07 Part 66`.

The authoritative design source remains `design-notes/07-commit-and-verification-model.md`. The verified REM extraction provides the immediate traceability layer without overriding the design source.

---

# 3. Review controls and results

| Control | Result | Evidence |
|---|---|---|
| Source-section coverage | Pass | Sections 1–89 are represented across Parts 1–66 |
| REM coverage | Pass after remediation | REM-07-001 through REM-07-656 are normatively represented or explicitly accounted for |
| REL-COM continuity | Pass after remediation | REL-COM-001 through REL-COM-339 are continuous and unique |
| Required requirement fields | Pass | All 339 requirements contain title, level, normative keyword, statement, rationale, source and related-invariant treatment |
| Normative keyword use | Pass after remediation | Every declared keyword is explicitly emphasised in its statement; compound declarations use the established slash convention |
| Duplicate identifiers, titles and statements | Pass | No duplicate identifier, title or identical normative statement was found |
| Authoritative traceability | Pass | Every catalogue requirement cites one or more REM-07 entries and the authoritative design note |
| Canonical terminology | Pass | No competing protocol definition or unsupported replacement vocabulary was introduced |
| Related-invariant treatment | Pass | Every requirement contains invariant treatment and every cited CI/AI identifier exists in EA-03 |
| Non-normative treatment | Pass | Examples, risk analysis and scenario fixtures are accounted for without inappropriate REL-COM generation |
| Compliance-scenario strength | Pass | REL-COM-334 retains Section 86 `SHOULD`; all fixture-specific conditions remain explicitly accounted for |
| Open-question preservation | Pass | REM-07-626 through REM-07-637 remain unresolved and generate no REL-COM identifier |
| Encrypted-Blob question preservation | Pass | Part 45 records the design obligation and permitted design space without selecting plaintext, ciphertext or layered identity |
| Provisional-status preservation | Pass after remediation | Explicit modal Section 88 decisions generate REL-COM-335 through REL-COM-338; fourteen non-modal assumptions remain unnumbered |
| Model completion | Pass | REM-07-656 and REL-COM-339 preserve the final independent-verification principle |

---

# 4. Coverage and sequence verification

| Catalogue parts | Source sections | REM range | REL-COM range | Requirement count |
|---:|---:|---:|---:|---:|
| 1–10 | 1–19 | REM-07-001–183 | REL-COM-001–055 | 55 |
| 11–20 | 20–35 | REM-07-184–288 | REL-COM-056–111 | 56 |
| 21–30 | 36–52 | REM-07-289–377 | REL-COM-112–156 | 45 |
| 31–40 | 53–63 | REM-07-378–440 | REL-COM-157–198 | 42 |
| 41–50 | 64–73 | REM-07-441–498 | REL-COM-199–245 | 47 |
| 51–60 | 74–83 | REM-07-499–556 | REL-COM-246–291 | 46 |
| 61–66 | 84–89 | REM-07-557–656 | REL-COM-292–339 | 48 |
| **Total** | **1–89** | **REM-07-001–656** | **REL-COM-001–339** | **339** |

Identifier scanning confirms no gap, duplicate, reassignment or out-of-order transition across part boundaries.

## 4.1 Normative-keyword distribution

| Keyword | Requirements |
|---|---:|
| MUST | 128 |
| MUST NOT | 38 |
| SHOULD | 67 |
| SHOULD NOT | 15 |
| MAY | 81 |
| NOT REQUIRED | 1 |
| MUST / MUST NOT | 6 |
| MAY / SHOULD | 1 |
| MAY / MUST NOT | 2 |
| **Total** | **339** |

Every declared operative keyword appears explicitly and in bold in its statement.

---

# 5. Non-normative, unresolved and provisional treatment

## 5.1 Non-normative material and compliance scenario

Illustrative cryptographic structures, retention modes, privacy risks, anchoring systems, residual Provider risks and test fixtures remain traceable without being promoted into unsupported protocol obligations.

REL-COM-334 represents only the source recommendation that a basic implementation should pass the complete Section 86 scenario. REM-07-600 through REM-07-624 remain fixture-specific conditions covering Genesis creation, Record creation and update, stale-Head rejection, key rotation, migration, Fork detection and resolution.

## 5.2 Open design questions

REM-07-626 through REM-07-637 preserve all twelve Section 87 questions. They remain unresolved, individually traceable and outside REL-COM numbering. The catalogue selects no canonical encoding, authenticated data structure, key-custody model, individual-signature policy, Checkpoint policy, pruning minimum, witnessing status, timestamp profile, hash profile, encrypted-Blob identity, Fork-resolution authority or local-first complexity budget.

The earlier Section 68 encrypted-Blob identity issue also remains visibly unresolved in Part 45.

## 5.3 Provisional v0.1 decisions

Part 65 preserves all eighteen Section 88 decisions as provisional.

Consistent with established EA treatment:

- REL-COM-335 preserves the explicit delegated-key `MAY`;
- REL-COM-336 preserves the explicit checkpointing or archival `MAY`;
- REL-COM-337 preserves the explicit erasure-with-evidence `MAY`;
- REL-COM-338 preserves the explicit Provider-independent-tooling `MUST`; and
- the fourteen decisions without an explicit RFC 2119 keyword remain unnumbered provisional assumptions.

No provisional statement is presented as final canonical design.

---

# 6. Findings and resolutions

## EA-05R-07-F01 — Compressed residual-risk traceability

**Severity:** Low

**Affected scope:** EA-05-07 Part 52, non-normative material accounting.

The residual Provider-risk accounting used a compressed REM-07-504–509 range. The prose preserved all six risks, but literal identifier scanning omitted REM-07-505 through REM-07-508.

### Resolution

**Resolved.** Part 52 now enumerates all six residual-risk identifiers and preserves their non-normative status. No risk statement was converted into a permission or requirement.

Remediation commit: `0994acc23148a1eb66926429cdd68b926df38eb4`.

---

## EA-05R-07-F02 — Compound-keyword delimiter inconsistency

**Severity:** Low

**Affected scope:** EA-05-07 Part 62, REL-COM-327 and REL-COM-333.

Both statements correctly used and emphasised `MAY` and `MUST NOT`, but their Normative Keyword fields used a comma rather than the established slash convention.

### Resolution

**Resolved.** Both fields now declare `MAY / MUST NOT`. Statements, identifiers, sources, rationales, qualifications and normative effects are unchanged.

Remediation commit: `cb1fbb88e2e122e0d73f46c8fbf756d3c5c1f03b`.

---

## EA-05R-07-F03 — Explicit modal provisional decisions left unnumbered

**Severity:** Medium

**Affected scope:** EA-05-07 Parts 65 and 66.

The initial Part 65 register left all Section 88 decisions unnumbered. Established EA treatment requires provisional decisions carrying explicit RFC 2119 language to generate catalogue identifiers while non-modal provisional assumptions remain unnumbered.

### Resolution

**Resolved.**

- REM-07-645, REM-07-651 and REM-07-652 now generate provisional `MAY` requirements REL-COM-335 through REL-COM-337.
- REM-07-655 now generates provisional `MUST` requirement REL-COM-338.
- Fourteen non-modal provisional assumptions remain unnumbered.
- The final core principle moved from REL-COM-335 to REL-COM-339 without wording, source, qualification or normative-effect change.

Remediation commits:

- `4637405f97aebeefb33f8a9c0b03a9450832169c`;
- `efcdb09ed17c75b4d396a27a70ecae8074d31a8d`.

---

# 7. Review notes

## 7.1 Verification boundaries

The catalogue consistently separates:

- integrity from content safety;
- verification from moderation;
- provenance from factual truth;
- cryptographic protection from availability and privacy safeguards; and
- Provider attestation from Identity authority.

## 7.2 Migration and recovery

Destination verification, critical-failure gating, cross-Provider comparison and Recovery Commit transparency preserve their source strength. Count equality remains insufficient, and recovery cannot conceal lost or rejected history.

## 7.3 Required operations and invariants

REL-COM-292 through REL-COM-316 preserve all twenty-five required v0.1 operations. REL-COM-319 through REL-COM-333 preserve all fifteen Commit invariants independently.

Witnessing and absence proofs remain optional only in the first reference implementation.

## 7.4 Infrastructure neutrality

External anchoring, Transparency Logs and global consensus remain optional or unnecessary as specified. No blockchain, anchoring service, Transparency Log operator or global consensus mechanism is selected.

---

# 8. Review verdict

EA-05-07 passes the completed subsystem-level editorial review.

Verification confirms:

- Sections 1–89 are fully covered;
- REM-07-001 through REM-07-656 are completely accounted for;
- REL-COM-001 through REL-COM-339 are continuous and unique;
- all 339 requirements contain the required catalogue fields;
- all operative keywords and compound declarations follow established formatting;
- normative strength and material qualifications are preserved;
- no duplicate identifier, title or normative statement remains;
- every cited invariant identifier is valid;
- non-normative examples, analysis and scenario fixtures remain non-normative;
- all twelve Section 87 questions remain unresolved;
- the encrypted-Blob identity choice remains unresolved;
- all Section 88 decisions remain visibly provisional with modal treatment corrected; and
- the final independent-verification principle remains mandatory.

EA-05R-07 is complete and EA-05-07 is ready for canonical assembly. Canonical assembly must preserve every unresolved-question register entry, provisional marker and qualification and must not present any open design choice as settled.

---

# 9. Completion checklist

- [x] All sixty-six catalogue parts were reviewed.
- [x] All source sections were checked for coverage.
- [x] REL-COM-001 through REL-COM-339 were checked for continuity and uniqueness.
- [x] All required requirement fields were checked.
- [x] Declared normative keywords were checked against statement emphasis.
- [x] Duplicate identifiers, titles and normative statements were checked.
- [x] REM and authoritative-source traceability were checked.
- [x] Related-invariant identifiers were validated against EA-03.
- [x] Non-normative examples and scenario fixtures remain non-normative.
- [x] Section 86 remains at `SHOULD` strength.
- [x] Section 87 questions remain unresolved.
- [x] Section 88 provisional treatment follows established modal/non-modal rules.
- [x] The encrypted-Blob design issue remains unresolved.
- [x] The three review findings are resolved.
- [x] REL-COM-339 preserves the final core principle.

---

# Document status

**Complete**
