# REM-07 Part 9 — Commit and Verification Requirement Extraction Matrix (Sections 41–45)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 41–45 of `design-notes/07-commit-and-verification-model.md`.

The authoritative design source remains the sole normative source. This part continues the verified REM-07 sequence from `REM-07-318`.

---

## Extraction scope

This part covers Sections 41–45: Checkpoint purposes and trust, Witness definition, Witness statements and Witness privacy.

Requirement identifiers continue at `REM-07-319`.

---

# 41. Checkpoint purposes

## REM-07-319 — Faster verification

**Source**  
Section 41: “Checkpoints may support” faster verification.

**Requirement**  
A Checkpoint MAY support faster verification.

**Classification**  
Checkpoint purpose; performance; verification.

---

## REM-07-320 — Backup validation

**Source**  
Section 41: “Checkpoints may support” backup validation.

**Requirement**  
A Checkpoint MAY support backup validation.

**Classification**  
Checkpoint purpose; backup integrity; verification.

---

## REM-07-321 — Migration support

**Source**  
Section 41: “Checkpoints may support” migration.

**Requirement**  
A Checkpoint MAY support migration verification.

**Classification**  
Checkpoint purpose; migration; verification.

---

## REM-07-322 — Recovery support

**Source**  
Section 41: “Checkpoints may support” recovery.

**Requirement**  
A Checkpoint MAY support Repository recovery.

**Classification**  
Checkpoint purpose; recovery; verification.

---

## REM-07-323 — Algorithm-upgrade support

**Source**  
Section 41: “Checkpoints may support” cryptographic algorithm upgrade.

**Requirement**  
A Checkpoint MAY support cryptographic algorithm upgrade.

**Classification**  
Checkpoint purpose; algorithm agility; verification.

---

## REM-07-324 — History-pruning support

**Source**  
Section 41: “Checkpoints may support” pruning old operational history.

**Requirement**  
A Checkpoint MAY support pruning old operational history.

**Classification**  
Checkpoint purpose; pruning; verification.

---

## REM-07-325 — Independent-witnessing support

**Source**  
Section 41: “Checkpoints may support” independent witnessing.

**Requirement**  
A Checkpoint MAY support independent witnessing.

**Classification**  
Checkpoint purpose; Witness evidence; verification.

---

## REM-07-326 — Checkpoint cannot conceal known invalid history

**Source**  
Section 41: “A checkpoint must not conceal known repository forks or invalid history.”

**Requirement**  
A Checkpoint MUST NOT conceal a known Repository fork or known invalid history.

**Classification**  
Checkpoint integrity; fork disclosure; history transparency.

---

# 42. Checkpoint trust

## REM-07-327 — Relay Identity Checkpoint signature

**Source**  
Section 42: “A checkpoint may be signed by” the Relay Identity.

**Requirement**  
A Checkpoint MAY be signed by the Relay Identity.

**Classification**  
Permitted Checkpoint signer; Identity authority; trust flexibility.

---

## REM-07-328 — Active-Provider Checkpoint signature

**Source**  
Section 42: “A checkpoint may be signed by” the active provider.

**Requirement**  
A Checkpoint MAY be signed by the active Provider.

**Classification**  
Permitted Checkpoint signer; Provider attestation; trust flexibility.

---

## REM-07-329 — Backup-Provider Checkpoint signature

**Source**  
Section 42: “A checkpoint may be signed by” an independent backup provider.

**Requirement**  
A Checkpoint MAY be signed by an independent backup Provider.

**Classification**  
Permitted Checkpoint signer; backup verification; trust flexibility.

---

## REM-07-330 — Witness-service Checkpoint signature

**Source**  
Section 42: “A checkpoint may be signed by” a witness service.

**Requirement**  
A Checkpoint MAY be signed by a Witness service.

**Classification**  
Permitted Checkpoint signer; independent observation; trust flexibility.

---

## REM-07-331 — Multi-party Checkpoint signatures

**Source**  
Section 42: “A checkpoint may be signed by” several parties.

**Requirement**  
A Checkpoint MAY be signed by several authorised parties.

**Classification**  
Permitted Checkpoint signer; multiple evidence; trust flexibility.

---

## REM-07-332 — Verifier selects required signatures

**Source**  
Section 42: “A verifier decides which signatures it requires.”

**Requirement**  
A verifier MUST be able to determine which Checkpoint signatures it requires.

**Classification**  
Verifier autonomy; trust policy; signature requirements.

---

## REM-07-333 — No forced global Checkpoint service

**Source**  
Section 42: “The protocol should not force all users to trust one global checkpoint service.”

**Requirement**  
The Relay Protocol SHOULD NOT require all users to trust one global Checkpoint service.

**Classification**  
Trust decentralisation; global-service avoidance; verifier autonomy.

---

# 43. Witness

## REM-07-334 — Witness definition

**Source**  
Section 43: “A Witness is an independent service that observes and signs a repository state or commit.”

**Requirement**  
A Witness MUST be an independent service capable of observing and signing a Repository state or Commit.

**Classification**  
Core actor definition; independent observation; signed evidence.

---

## REM-07-335 — Provider-equivocation detection

**Source**  
Section 43: “A witness may help detect” provider equivocation.

**Requirement**  
A Witness MAY help detect Provider equivocation.

**Classification**  
Witness capability; Provider accountability; independent verification.

---

## REM-07-336 — Hidden-fork detection

**Source**  
Section 43: “A witness may help detect” hidden forks.

**Requirement**  
A Witness MAY help detect hidden Repository forks.

**Classification**  
Witness capability; fork detection; independent verification.

---

## REM-07-337 — Retroactive-rewrite detection

**Source**  
Section 43: “A witness may help detect” retroactive history rewriting.

**Requirement**  
A Witness MAY help detect retroactive history rewriting.

**Classification**  
Witness capability; history integrity; independent verification.

---

## REM-07-338 — Inconsistent-served-state detection

**Source**  
Section 43: “A witness may help detect” inconsistent states served to different observers.

**Requirement**  
A Witness MAY help detect inconsistent Repository states served to different observers.

**Classification**  
Witness capability; split-view detection; independent verification.

---

## REM-07-339 — Witness does not own Repository

**Source**  
Section 43: “A witness does not own or control the repository.”

**Requirement**  
A Witness MUST NOT be treated as owning the Relay Repository it observes.

**Classification**  
Role boundary; non-ownership; Witness.

---

## REM-07-340 — Witness does not control Repository

**Source**  
Section 43: “A witness does not own or control the repository.”

**Requirement**  
A Witness MUST NOT control the Relay Repository merely because it observes or signs Repository state.

**Classification**  
Role boundary; non-control; Witness.

---

# 44. Witness statement

## REM-07-341 — Witness-statement JSON is non-normative

**Source**  
Section 44 provides example JSON containing Repository, observed Commit, observed time, Witness and signature.

**Requirement**  
**Non-normative Example:** a Witness statement may contain Repository, observed-Commit, observed-time, Witness and signature data.

**Classification**  
Non-normative; illustrative JSON; Witness statement.

---

## REM-07-342 — Witness statement proves witnessed observation

**Source**  
Section 44: “This proves that the witness observed the stated commit by the stated time according to its own clock.”

**Requirement**  
A valid Witness statement MUST provide evidence that the Witness observed the stated Commit by the stated time according to the Witness's own clock.

**Classification**  
Witness evidence; observation time; clock qualification.

**Notes**  
The statement does not independently prove exact real-world time.

---

# 45. Witness privacy

## REM-07-343 — No automatic public disclosure of private activity

**Source**  
Section 45: “Private repository activity should not automatically be disclosed to public witnesses.”

**Requirement**  
Private Repository activity SHOULD NOT be disclosed automatically to public Witnesses.

**Classification**  
Privacy; Witness disclosure; private Repository.

---

## REM-07-344 — Privacy-preserving approaches are non-normative

**Source**  
Section 45 lists witnessing only a Repository Head, State Root, Commit Identifier or encrypted commitment as possible approaches.

**Requirement**  
**Non-normative Example:** privacy-preserving witnessing may disclose only a Repository Head, State Root, Commit Identifier or encrypted commitment.

**Classification**  
Non-normative; illustrative privacy approaches; data minimisation.

---

## REM-07-345 — Record contents not required for existence attestation

**Source**  
Section 45: “A witness does not need record contents to attest that a repository state existed.”

**Requirement**  
Witnessing of Repository-state existence MUST NOT require disclosure of Relay Record contents.

**Classification**  
Data minimisation; private witnessing; state attestation.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 41–45; Section 46 and later requirements are excluded.
- Checkpoint purposes, Witness JSON and privacy-preserving techniques retain their source status.

## Numbering verification

- Previous endpoint: `REM-07-318`.
- Current range: `REM-07-319` through `REM-07-345`.
- Twenty-seven identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- Each Checkpoint purpose, signer type and Witness detection capability remains independently traceable.
- Witness-clock and private-activity qualifications remain explicit.

## Normative-language verification

- Checkpoint purposes and signer choices remain optional `MAY`.
- Known forks and invalid history cannot be concealed.
- Verifiers retain signature-policy autonomy.
- Global Checkpoint trust remains discouraged.
- Witness detection remains optional and does not confer ownership or control.
- Private Repository activity remains protected at `SHOULD NOT` strength.

## Non-normative verification

- JSON fields and privacy-preserving approaches remain non-normative.
- No global Witness, signature threshold or disclosure mechanism is selected.

## Editorial verification

- Checkpoint trust remains verifier-controlled.
- Witness observation remains independent evidence qualified by the Witness's own clock.
- Repository-state existence can be witnessed without exposing Record contents.
