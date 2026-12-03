# REM-07 Part 5 — Commit and Verification Requirement Extraction Matrix (Sections 21–25)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 21–25 of `design-notes/07-commit-and-verification-model.md`.

The authoritative design source remains the sole normative source. This part continues the verified REM-07 sequence from `REM-07-192`.

---

## Extraction scope

This part covers Sections 21–25: signing authority, Identity and Repository keys, Provider signing, Application submission signatures and Commit authorisation patterns.

Requirement identifiers continue at `REM-07-193`.

---

# 21. Signing authority

## REM-07-193 — Active identity-key signing

**Source**  
Section 21: “A commit may be signed by” an active identity signing key.

**Requirement**  
A Relay Commit MAY be signed by an active Identity signing key.

**Classification**  
Permitted signing path; direct identity authority; Commit authorisation.

---

## REM-07-194 — Authorised repository-key signing

**Source**  
Section 21: “A commit may be signed by” a repository signing key authorised by the Relay Identity.

**Requirement**  
A Relay Commit MAY be signed by a Repository signing key authorised by the Relay Identity.

**Classification**  
Permitted signing path; delegated Repository authority; Commit authorisation.

---

## REM-07-195 — Grant-bounded application-key signing

**Source**  
Section 21: “A commit may be signed by” a delegated application key within its grant.

**Requirement**  
A Relay Commit MAY be signed by a delegated Application key only within its valid Permission Grant.

**Classification**  
Permitted signing path; Application authority; Commit authorisation.

**Notes**  
The grant boundary remains a condition of this signing path.

---

## REM-07-196 — Threshold-authority signing

**Source**  
Section 21: “A commit may be signed by” a multi-party authority satisfying a defined threshold.

**Requirement**  
A Relay Commit MAY be signed by a multi-party authority that satisfies a defined threshold.

**Classification**  
Permitted signing path; multi-party authority; Commit authorisation.

---

## REM-07-197 — Recovery-authority signing

**Source**  
Section 21: “A commit may be signed by” a recovery authority during an authorised recovery operation.

**Requirement**  
A Relay Commit MAY be signed by a Recovery Authority during an authorised recovery operation.

**Classification**  
Permitted signing path; recovery authority; Commit authorisation.

**Notes**  
The path is limited to an authorised recovery operation.

---

## REM-07-198 — Commit identifies authority path

**Source**  
Section 21: “The commit must identify which authority path was used.”

**Requirement**  
A Relay Commit MUST identify the authority path used to sign it.

**Classification**  
Mandatory Commit field; authority traceability; verification.

---

# 22. Identity keys and repository keys

## REM-07-199 — Identity and Repository key distinction

**Source**  
Section 22: “Relay should distinguish between” Identity keys and Repository keys.

**Requirement**  
Relay SHOULD distinguish Identity keys from Repository keys.

**Classification**  
Recommended key separation; least authority; security architecture.

---

## REM-07-200 — High-authority Identity-key uses are non-normative

**Source**  
Section 22 lists Identity Document updates, Provider migration, Repository-key delegation and recovery configuration as examples of high-authority Identity-key changes.

**Requirement**  
**Non-normative Example:** an Identity key may authorise Identity Document updates, Provider migration, Repository-key delegation or recovery configuration.

**Classification**  
Non-normative; illustrative high-authority uses; Identity key.

---

## REM-07-201 — Repository keys support ordinary Commits

**Source**  
Section 22: a Repository key is “used for ordinary repository commits.”

**Requirement**  
A Repository key SHOULD be usable for ordinary Relay Repository Commits.

**Classification**  
Recommended key role; ordinary Commit signing; delegated authority.

---

## REM-07-202 — Repository-key rotation preserves Identity

**Source**  
Section 22: “The repository key may be rotated without changing the Relay Identity.”

**Requirement**  
A Repository key MAY be rotated without changing the Relay Identity.

**Classification**  
Key rotation; persistent identity; authority continuity.

---

## REM-07-203 — Repository-key compromise does not authorise migration

**Source**  
Section 22: compromise of a Repository key “should not automatically allow an attacker to” migrate the identity.

**Requirement**  
Compromise of a Repository key SHOULD NOT automatically authorise migration of the Relay Identity.

**Classification**  
Key-compromise boundary; migration authority; least authority.

---

## REM-07-204 — Repository-key compromise does not replace recovery authority

**Source**  
Section 22: compromise of a Repository key “should not automatically allow an attacker to” replace recovery authority.

**Requirement**  
Compromise of a Repository key SHOULD NOT automatically authorise replacement of the Recovery Authority.

**Classification**  
Key-compromise boundary; recovery authority; least authority.

---

## REM-07-205 — Repository-key compromise does not transfer identity control

**Source**  
Section 22: compromise of a Repository key “should not automatically allow an attacker to” transfer identity control.

**Requirement**  
Compromise of a Repository key SHOULD NOT automatically authorise transfer of Relay Identity control.

**Classification**  
Key-compromise boundary; Controller authority; least authority.

---

# 23. Provider signing

## REM-07-206 — Provider countersignature or attestation

**Source**  
Section 23: “A Relay Provider may countersign or attest that it accepted and served a commit.”

**Requirement**  
A Relay Provider MAY countersign or attest that it accepted and served a Commit.

**Classification**  
Provider attestation; acceptance evidence; optional signature.

---

## REM-07-207 — Provider signature cannot replace Identity authority

**Source**  
Section 23: “provider signature must not replace identity authority.”

**Requirement**  
A Provider signature MUST NOT replace Relay Identity authority.

**Classification**  
Authority separation; Provider non-ownership; signature boundary.

---

## REM-07-208 — Provider acceptance-time attestation

**Source**  
Section 23: “A provider attestation may prove” when the provider accepted the commit.

**Requirement**  
A Provider attestation MAY provide evidence of when the Provider accepted the Commit.

**Classification**  
Provider attestation; acceptance time; verification evidence.

---

## REM-07-209 — Provider served-state attestation

**Source**  
Section 23: “A provider attestation may prove” which repository state it served.

**Requirement**  
A Provider attestation MAY provide evidence of which Repository state the Provider served.

**Classification**  
Provider attestation; served state; verification evidence.

---

## REM-07-210 — Provider validation attestation

**Source**  
Section 23: “A provider attestation may prove” that the provider performed validation.

**Requirement**  
A Provider attestation MAY provide evidence of that the Provider performed validation.

**Classification**  
Provider attestation; validation; verification evidence.

---

## REM-07-211 — Provider service-version attestation

**Source**  
Section 23: “A provider attestation may prove” which service version processed it.

**Requirement**  
A Provider attestation MAY provide evidence of which service version processed the Commit.

**Classification**  
Provider attestation; service version; verification evidence.

---

## REM-07-212 — History remains verifiable after Provider exit

**Source**  
Section 23: “The user’s repository history must remain verifiable after leaving that provider.”

**Requirement**  
A user's Relay Repository history MUST remain verifiable after the user leaves the Provider.

**Classification**  
Provider replaceability; historical verification; portability.

---

# 24. Application submission signature

## REM-07-213 — Application may sign submitted Operation

**Source**  
Section 24: “An application may sign the operation it submits.”

**Requirement**  
An Application MAY sign an Operation that it submits.

**Classification**  
Application submission; signature; provenance.

---

## REM-07-214 — Application-preparation proof

**Source**  
Section 24: an Application submission signature “can prove” which application prepared the operation.

**Requirement**  
An Application submission signature MAY provide evidence of which Application prepared the Operation.

**Classification**  
Submission proof; Application attribution; provenance.

---

## REM-07-215 — Installation-submission proof

**Source**  
Section 24: an Application submission signature “can prove” which installation submitted it.

**Requirement**  
An Application submission signature MAY provide evidence of which installation submitted the Operation.

**Classification**  
Submission proof; installation attribution; provenance.

---

## REM-07-216 — Transit-integrity proof

**Source**  
Section 24: an Application submission signature “can prove” that the operation was not altered in transit.

**Requirement**  
An Application submission signature MAY provide evidence of that the Operation was not altered in transit.

**Classification**  
Submission proof; transport integrity; provenance.

---

## REM-07-217 — Repository may include signed Operation

**Source**  
Section 24: “The repository may then include the operation in an identity-authorised commit.”

**Requirement**  
A Relay Repository MAY include an Application-signed Operation in an Identity-authorised Commit after applicable validation.

**Classification**  
Repository acceptance; layered signatures; authority validation.

---

## REM-07-218 — Submission and acceptance proofs remain distinct

**Source**  
Section 24 creates “two distinct proofs: application submission; repository acceptance.”

**Requirement**  
An implementation MUST distinguish proof of Application submission from proof of Repository acceptance.

**Classification**  
Proof separation; provenance; canonical acceptance.

---

## REM-07-219 — Application signature alone is not canonical

**Source**  
Section 24: “The application submission signature does not by itself make the operation canonical.”

**Requirement**  
An implementation MUST NOT treat an Application submission signature alone as making an Operation canonical.

**Classification**  
Canonical-state boundary; Application authority; Repository acceptance.

---

# 25. Commit authorisation patterns

## REM-07-220 — Direct Identity signing pattern

**Source**  
Section 25.1 describes direct Identity signing in which “The identity signs each commit.”

**Requirement**  
Relay MAY support a direct Identity signing pattern in which the Relay Identity signs each Commit.

**Classification**  
Permitted authorisation pattern; direct signing; Identity authority.

---

## REM-07-221 — Direct-signing uses are non-normative

**Source**  
Section 25.1 lists self-hosting, high-security Repositories and local-first Applications as suitable uses.

**Requirement**  
**Non-normative Example:** direct Identity signing may suit self-hosting, high-security Repositories or local-first Applications.

**Classification**  
Non-normative; illustrative deployment uses; direct signing.

---

## REM-07-222 — Delegated Repository signing pattern

**Source**  
Section 25.2: “The identity authorises a repository key operated by the provider or user device.”

**Requirement**  
Relay MAY support delegated Repository signing in which the Relay Identity authorises a Repository key operated by a Provider or user device.

**Classification**  
Permitted authorisation pattern; delegated signing; Repository key.

---

## REM-07-223 — Delegated-signing uses are non-normative

**Source**  
Section 25.2 lists managed hosting, ordinary user experience and background Repository Operations as suitable uses.

**Requirement**  
**Non-normative Example:** delegated Repository signing may suit managed hosting, ordinary user experience or background Repository Operations.

**Classification**  
Non-normative; illustrative deployment uses; delegated signing.

---

## REM-07-224 — Application-scoped signing pattern

**Source**  
Section 25.3: “An application signs operations using a delegated key, and the repository validates the grant before accepting them.”

**Requirement**  
Relay MAY support Application-scoped signing in which an Application signs Operations using a delegated key.

**Classification**  
Permitted authorisation pattern; Application signing; delegated key.

---

## REM-07-225 — Application-scoped grant validation

**Source**  
Section 25.3 requires that “the repository validates the grant before accepting” Application-signed Operations.

**Requirement**  
A Relay Repository MUST validate the applicable Permission Grant before accepting an Application-scoped signed Operation.

**Classification**  
Mandatory authority validation; Permission Grant; Repository acceptance.

---

## REM-07-226 — Threshold signing pattern

**Source**  
Section 25.4: “Several authorised parties approve a high-authority commit.”

**Requirement**  
Relay MAY support threshold signing in which several authorised parties approve a high-authority Commit.

**Classification**  
Permitted authorisation pattern; threshold authority; multi-party control.

---

## REM-07-227 — Threshold-signing uses are non-normative

**Source**  
Section 25.4 lists organisations, guardianship and sensitive migrations as suitable uses.

**Requirement**  
**Non-normative Example:** threshold signing may suit organisations, guardianship or sensitive migrations.

**Classification**  
Non-normative; illustrative high-authority uses; threshold signing.

---

## REM-07-228 — Commit authority path is inspectable

**Source**  
Section 25: “The commit must make the authority path inspectable.”

**Requirement**  
A Relay Commit MUST make its authority path inspectable.

**Classification**  
Authority transparency; Commit verification; auditability.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 21–25; Section 26 and later timestamp requirements are excluded.
- Suitable-use lists remain illustrative.

## Numbering verification

- Previous endpoint: `REM-07-192`.
- Current range: `REM-07-193` through `REM-07-228`.
- Thirty-six identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- Signing paths, attestable claims and authorisation patterns remain independently traceable.
- Grant, recovery-operation and threshold qualifications remain explicit.

## Normative-language verification

- Signing and authorisation-pattern alternatives remain `MAY`.
- Authority-path identification and inspection remain `MUST`.
- Identity and Repository key separation remains `SHOULD`.
- Repository-key compromise boundaries remain `SHOULD NOT`.
- Provider signatures remain optional and cannot replace Identity authority.
- Application submission signatures remain distinct from Repository acceptance.

## Non-normative verification

- Deployment and suitability examples remain non-normative.
- No one signing pattern is selected as the mandatory Relay v0.1 pattern.

## Editorial verification

- Provider operation does not become Identity authority.
- Application provenance does not become canonical acceptance.
- Repository-key compromise does not automatically confer high-authority Identity powers.
- Every Commit retains an inspectable authority path.
