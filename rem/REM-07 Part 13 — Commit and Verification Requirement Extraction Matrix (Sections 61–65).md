# REM-07 Part 13 — Commit and Verification Requirement Extraction Matrix (Sections 61–65)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 61–65 of `design-notes/07-commit-and-verification-model.md`.

The authoritative design source remains the sole normative source. This part continues the verified REM-07 sequence from `REM-07-418`.

---

## Extraction scope

This part covers Sections 61–65: offline verification, independent verifiers, verification errors, warnings and Schema verification.

Requirement identifiers continue at `REM-07-419`.

---

# 61. Offline verification

## REM-07-419 — Provider-independent export verification

**Source**  
Section 61: “A repository export must be verifiable without contacting the former provider...”

**Requirement**  
A Relay Repository export MUST be verifiable without contacting the former Provider when the verifier possesses the required verification material.

**Classification**  
Offline verification; Provider independence; export portability.

---

## REM-07-420 — Export-package availability

**Source**  
Section 61 conditions offline verification on the verifier having export package.

**Requirement**  
For offline export verification, the verifier MUST possess the export package.

**Classification**  
Offline-verification prerequisite; export content; completeness.

---

## REM-07-421 — Identity-Document availability

**Source**  
Section 61 conditions offline verification on the verifier having required Identity Documents.

**Requirement**  
For offline export verification, the verifier MUST possess the required Identity Documents.

**Classification**  
Offline-verification prerequisite; historical authority; completeness.

---

## REM-07-422 — Schema availability

**Source**  
Section 61 conditions offline verification on the verifier having schemas.

**Requirement**  
For offline export verification, the verifier MUST possess the required Schemas.

**Classification**  
Offline-verification prerequisite; Schema verification; completeness.

---

## REM-07-423 — Public-key availability

**Source**  
Section 61 conditions offline verification on the verifier having public keys.

**Requirement**  
For offline export verification, the verifier MUST possess the required public keys.

**Classification**  
Offline-verification prerequisite; signature verification; completeness.

---

## REM-07-424 — Revocation-information availability

**Source**  
Section 61 conditions offline verification on the verifier having revocation information.

**Requirement**  
For offline export verification, the verifier MUST possess the required revocation information.

**Classification**  
Offline-verification prerequisite; key lifecycle; completeness.

---

## REM-07-425 — Trusted-Checkpoint availability

**Source**  
Section 61 conditions offline verification on the verifier having trusted checkpoints where used.

**Requirement**  
For offline export verification, the verifier MUST possess the required trusted Checkpoints where Checkpoints are used.

**Classification**  
Offline-verification prerequisite; Checkpoint trust; completeness.

**Notes**  
The “where used” qualification remains explicit.

---

## REM-07-426 — Offline verification supports Provider independence

**Source**  
Section 61: “Offline verification is essential for provider independence.”

**Requirement**  
The Commit and Verification Model MUST support offline verification as a Provider-independence capability.

**Classification**  
Provider replaceability; independent verification; portability.

---

# 62. Independent verifier

## REM-07-427 — Independent verification tool support

**Source**  
Section 62: “Relay should support an independent verification tool...”

**Requirement**  
Relay SHOULD support an independent Repository-verification tool.

**Classification**  
Recommended tooling; independent verification; portability evidence.

---

## REM-07-428 — Verifier not operated by Repository Provider

**Source**  
Section 62 specifies a tool “that is not operated by the repository provider.”

**Requirement**  
An independent verification tool MUST NOT be operated by the Provider of the Repository being verified.

**Classification**  
Independence boundary; Provider trust reduction; verifier role.

---

## REM-07-429 — Verifier-report example is non-normative

**Source**  
Section 62 illustrates reporting Repository identity, Commit chain, current Head, Record and Blob counts, invalid signatures, missing Commits, unknown Schemas and detected Forks.

**Requirement**  
**Non-normative Example:** an independent verifier may report identity, history, Head, content counts, signature failures, missing Commits, unknown Schemas and Forks.

**Classification**  
Non-normative; illustrative report; verifier output.

---

## REM-07-430 — Independent verification proves portability

**Source**  
Section 62: “This tool is an important part of proving portability.”

**Requirement**  
An independent verification tool SHOULD provide evidence usable to assess Relay portability.

**Classification**  
Portability evidence; independent verifier; compliance support.

---

# 63. Verification error classes

## REM-07-431 — Clear verification-failure grouping

**Source**  
Section 63: “Verification failures should be grouped clearly.”

**Requirement**  
A verifier SHOULD group verification failures into clear error classes.

**Classification**  
Recommended error model; diagnostics; interoperability.

---

## REM-07-432 — Integrity-failure classification

**Source**  
Section 63 defines Integrity failure where content does not match its hash.

**Requirement**  
A verifier SHOULD classify content does not match its hash as an Content Hash mismatch failure rather than an unrelated failure class.

**Classification**  
Verification error class; Content Hash mismatch; diagnostic precision.

---

## REM-07-433 — Authority-failure classification

**Source**  
Section 63 defines Authority failure where a Signature or Permission Grant is invalid.

**Requirement**  
A verifier SHOULD classify a Signature or Permission Grant is invalid as an authority validity failure rather than an unrelated failure class.

**Classification**  
Verification error class; authority validity; diagnostic precision.

---

## REM-07-434 — Continuity-failure classification

**Source**  
Section 63 defines Continuity failure where Commit ancestry is missing or inconsistent.

**Requirement**  
A verifier SHOULD classify Commit ancestry is missing or inconsistent as an history continuity failure rather than an unrelated failure class.

**Classification**  
Verification error class; history continuity; diagnostic precision.

---

## REM-07-435 — State-failure classification

**Source**  
Section 63 defines State failure where resulting state does not match the declared State Root.

**Requirement**  
A verifier SHOULD classify resulting state does not match the declared State Root as an state integrity failure rather than an unrelated failure class.

**Classification**  
Verification error class; state integrity; diagnostic precision.

---

## REM-07-436 — Identity-failure classification

**Source**  
Section 63 defines Identity failure where the signing key was not valid for the Relay Identity.

**Requirement**  
A verifier SHOULD classify the signing key was not valid for the Relay Identity as an Identity authority failure rather than an unrelated failure class.

**Classification**  
Verification error class; Identity authority; diagnostic precision.

---

## REM-07-437 — Completeness-failure classification

**Source**  
Section 63 defines Completeness failure where required Records, Commits or Blobs are missing.

**Requirement**  
A verifier SHOULD classify required Records, Commits or Blobs are missing as an export completeness failure rather than an unrelated failure class.

**Classification**  
Verification error class; export completeness; diagnostic precision.

---

## REM-07-438 — Schema-failure classification

**Source**  
Section 63 defines Schema failure where Record content does not match its declared Schema.

**Requirement**  
A verifier SHOULD classify Record content does not match its declared Schema as an Schema validity failure rather than an unrelated failure class.

**Classification**  
Verification error class; Schema validity; diagnostic precision.

---

## REM-07-439 — Fork-failure classification

**Source**  
Section 63 defines Fork failure where competing Repository histories exist.

**Requirement**  
A verifier SHOULD classify competing Repository histories exist as an Fork detection failure rather than an unrelated failure class.

**Classification**  
Verification error class; Fork detection; diagnostic precision.

---

## REM-07-440 — No generic invalid-Repository collapse

**Source**  
Section 63: error classes “should not be collapsed into a generic ‘invalid repository’ response.”

**Requirement**  
A verifier SHOULD NOT collapse distinct verification failures into one generic `invalid repository` response.

**Classification**  
Diagnostic specificity; error interoperability; remediation.

---

# 64. Verification warnings

## REM-07-441 — Warnings distinct from failures

**Source**  
Section 64: “Some findings may be warnings rather than failures.”

**Requirement**  
A verifier MAY classify a finding as a warning rather than a verification failure where the finding does not invalidate the verified claim.

**Classification**  
Warning semantics; proportional result; verification.

---

## REM-07-442 — Warning examples are non-normative

**Source**  
Section 64 lists preserved unknown Schemas, unwitnessed historical time, historically valid old algorithms, intentionally omitted Blobs and self-declared Application provenance as examples.

**Requirement**  
**Non-normative Example:** warnings may cover unknown Schemas, unwitnessed time, old valid algorithms, intentional omission or self-declared provenance.

**Classification**  
Non-normative; illustrative warnings; verifier output.

---

## REM-07-443 — Cryptographic-failure distinction

**Source**  
Section 64: “A verifier should distinguish” cryptographic failure.

**Requirement**  
A verifier SHOULD distinguish cryptographic failure from the other verification-result categories.

**Classification**  
Verification-result class; cryptographic validity; diagnostic precision.

---

## REM-07-444 — Incomplete-evidence distinction

**Source**  
Section 64: “A verifier should distinguish” incomplete evidence.

**Requirement**  
A verifier SHOULD distinguish incomplete evidence from the other verification-result categories.

**Classification**  
Verification-result class; evidence completeness; diagnostic precision.

---

## REM-07-445 — Unsupported-interpretation distinction

**Source**  
Section 64: “A verifier should distinguish” unsupported interpretation.

**Requirement**  
A verifier SHOULD distinguish unsupported interpretation from the other verification-result categories.

**Classification**  
Verification-result class; interpretation support; diagnostic precision.

---

## REM-07-446 — Policy-warning distinction

**Source**  
Section 64: “A verifier should distinguish” policy warning.

**Requirement**  
A verifier SHOULD distinguish policy warning from the other verification-result categories.

**Classification**  
Verification-result class; policy status; diagnostic precision.

---

# 65. Schema verification

## REM-07-447 — Historical Schema-version validation

**Source**  
Section 65: “A verifier must validate records against the schema version applicable when the record was accepted.”

**Requirement**  
A verifier MUST validate a Relay Record against the Schema version applicable when that Record was accepted.

**Classification**  
Historical Schema validation; Record validity; versioning.

---

## REM-07-448 — No retroactive invalidation from later Schema changes

**Source**  
Section 65: later Schema changes “must not retroactively make historical records invalid unless the schema explicitly defines such behaviour.”

**Requirement**  
A later Schema change MUST NOT retroactively invalidate a historical Relay Record unless the Schema explicitly defines that behaviour.

**Classification**  
Historical validity; Schema evolution; explicit exception.

---

## REM-07-449 — Schema versioning

**Source**  
Section 65: “Schemas themselves should be” versioned.

**Requirement**  
A Schema SHOULD be versioned.

**Classification**  
Recommended Schema property; Schema evolution; independent verification.

---

## REM-07-450 — Schema integrity addressing

**Source**  
Section 65: “Schemas themselves should be” integrity-addressed.

**Requirement**  
A Schema SHOULD be integrity-addressed.

**Classification**  
Recommended Schema property; Schema integrity; independent verification.

---

## REM-07-451 — Schema retrievability

**Source**  
Section 65: “Schemas themselves should be” retrievable.

**Requirement**  
A Schema SHOULD be retrievable.

**Classification**  
Recommended Schema property; verification availability; independent verification.

---

## REM-07-452 — Schema publisher attribution

**Source**  
Section 65: “Schemas themselves should be” attributable to a publisher.

**Requirement**  
A Schema SHOULD be attributable to its publisher.

**Classification**  
Recommended Schema property; publisher accountability; independent verification.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 61–65; Section 66 and later Schema-disappearance requirements are excluded.
- Verifier-output and warning examples remain illustrative.

## Numbering verification

- Previous endpoint: `REM-07-418`.
- Current range: `REM-07-419` through `REM-07-452`.
- Thirty-four identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- Offline prerequisites, error classes, warning distinctions and Schema properties remain independently traceable.
- “Where used” and explicit retroactivity exceptions remain visible.

## Normative-language verification

- Offline export verification remains mandatory when required material is available.
- Independent-verifier support remains `SHOULD`; Provider operation is prohibited.
- Error and warning classification remains recommendation-level.
- Distinct failures are not collapsed into a generic response.
- Historical Schema validation remains mandatory.
- Later Schema changes cannot silently invalidate history.

## Non-normative verification

- Example reports and warning values remain non-normative.
- No verifier output schema or error-code serialisation is selected.

## Editorial verification

- Portability evidence remains independently obtainable after leaving a Provider.
- Failure classes remain diagnostically precise.
- Warnings do not silently become failures.
- Historical Record validity remains tied to the Schema applicable at acceptance time.
