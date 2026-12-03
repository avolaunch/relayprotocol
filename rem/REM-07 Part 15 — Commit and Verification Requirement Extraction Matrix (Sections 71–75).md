# REM-07 Part 15 — Commit and Verification Requirement Extraction Matrix (Sections 71–75)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 71–75 of `design-notes/07-commit-and-verification-model.md`.

The authoritative design source remains the sole normative source. This part continues the verified REM-07 sequence from `REM-07-487`.

---

## Extraction scope

This part covers Sections 71–75: Verification receipt, external anchoring, Transparency Log, global-consensus boundaries and provider-trust reduction.

Requirement identifiers continue at `REM-07-488`.

---

# 71. Verification receipt

## REM-07-488 — Signed verification receipt permitted

**Source**  
Section 71: “A verification process may produce a signed receipt.”

**Requirement**  
A verification process MAY produce a signed verification receipt.

**Classification**  
Verification output; signed receipt; implementation permission.

---

## REM-07-489 — Verification-receipt structure is non-normative

**Source**  
Section 71 provides an example JSON verification receipt.

**Requirement**  
**Non-normative Example:** a verification receipt may identify the Repository, verified Head, verified State Root, verification mode, verification time, verifier, result and verifier signature.

**Classification**  
Non-normative; illustrative receipt structure; verification evidence.

---

## REM-07-490 — Receipt records the performed check

**Source**  
Section 71: “A receipt records what was checked...”

**Requirement**  
A verification receipt MUST identify or otherwise bind the verification result to what was checked.

**Classification**  
Receipt semantics; verification scope; evidence binding.

---

## REM-07-491 — Receipt is not an eternal truth guarantee

**Source**  
Section 71: a receipt is “not an eternal guarantee of repository truth.”

**Requirement**  
An implementation MUST NOT represent a verification receipt as an eternal guarantee of Repository truth.

**Classification**  
Verification boundary; receipt qualification; truth claim.

---

# 72. External anchoring

## REM-07-492 — External checkpoint anchoring permitted

**Source**  
Section 72: “A repository may optionally anchor a checkpoint in an external system.”

**Requirement**  
A Repository MAY anchor a checkpoint in an external system.

**Classification**  
Optional anchoring; Repository checkpoint; external evidence.

---

## REM-07-493 — Anchoring systems are non-normative examples

**Source**  
Section 72 lists a public transparency log, trusted timestamp service, institutional archive, distributed ledger and public blockchain as possible systems.

**Requirement**  
**Non-normative Examples:** external checkpoint anchoring may use a public transparency log, trusted timestamp service, institutional archive, distributed ledger or public blockchain.

**Classification**  
Non-normative; illustrative infrastructure; external anchoring.

---

## REM-07-494 — External anchoring remains optional

**Source**  
Section 72: “External anchoring is optional.”

**Requirement**  
Relay implementations and Repository controllers MUST NOT be required to use external checkpoint anchoring.

**Classification**  
Optional feature; implementation freedom; external dependency.

---

## REM-07-495 — No mandatory anchoring infrastructure

**Source**  
Section 72: “Relay must not require one specific anchoring infrastructure.”

**Requirement**  
Relay MUST NOT require one specific external anchoring infrastructure.

**Classification**  
Infrastructure neutrality; interoperability; external anchoring.

---

# 73. Transparency log

## REM-07-496 — Transparency Log recording permitted

**Source**  
Section 73: a Transparency Log “may record repository checkpoints or Identity Document updates in an append-only public structure.”

**Requirement**  
A Transparency Log MAY record Repository checkpoints or Identity Document updates in an append-only public structure.

**Classification**  
Transparency Log; checkpoint publication; Identity Document history.

---

## REM-07-497 — Transparency-log detection benefits are non-normative

**Source**  
Section 73 states that a Transparency Log can help detect hidden rewrites, inconsistent Identity Documents, provider equivocation and backdated changes.

**Requirement**  
**Non-normative Security Analysis:** an append-only public Transparency Log can help detect hidden rewrites, inconsistent Identity Documents, Provider equivocation and backdated changes.

**Classification**  
Non-normative; threat detection; transparency benefit.

---

## REM-07-498 — Record contents need not enter Transparency Log

**Source**  
Section 73: “A transparency log need not contain record contents.”

**Requirement**  
A Transparency Log is NOT REQUIRED to contain Relay Record contents.

**Classification**  
Data minimisation; content confidentiality; Transparency Log scope.

---

# 74. Global consensus is unnecessary

## REM-07-499 — Repository histories are individually controlled

**Source**  
Section 74: “Relay repositories are individually controlled histories.”

**Requirement**  
A Relay Repository history MUST remain controlled according to the authority applicable to that individual Repository rather than by global transaction consensus.

**Classification**  
Repository authority; decentralised control; consensus boundary.

---

## REM-07-500 — No global consensus for every Repository event

**Source**  
Section 74: “The world does not need to agree on every post, update or private record.”

**Requirement**  
Relay MUST NOT require global network consensus for every post, update or private Relay Record.

**Classification**  
Consensus boundary; scalability; Repository-local history.

---

## REM-07-501 — Consensus questions are narrowly scoped

**Source**  
Section 74: consensus is needed only over questions such as valid identity authority, the controller-recognised Repository Head and migration cutover.

**Requirement**  
Any consensus requirement in this model MUST be limited to authority or continuity questions such as which identity authority is valid, which Repository Head the controller recognises, or whether a migration cutover occurred.

**Classification**  
Consensus scope; identity authority; Repository continuity.

---

## REM-07-502 — Signed identity authority may resolve scoped questions

**Source**  
Section 74: “These can be resolved through signed identity authority rather than global network consensus.”

**Requirement**  
Relay MAY resolve scoped identity-authority, Repository-Head and migration-cutover questions through signed identity authority instead of global network consensus.

**Classification**  
Authority resolution; signed evidence; consensus alternative.

---

# 75. Provider trust reduction

## REM-07-503 — Cryptography does not eliminate Provider trust

**Source**  
Section 75: “The Commit and Verification Model reduces, but does not eliminate, provider trust.”

**Requirement**  
An implementation MUST NOT represent the Commit and Verification Model as eliminating all trust in a Provider.

**Classification**  
Trust boundary; security claim; Provider dependence.

---

## REM-07-504 — Service refusal remains possible

**Source**  
Section 75: “A provider may still” refuse service.

**Requirement**  
**Non-normative Risk Statement:** a Provider may still refuse service despite cryptographic verification.

**Classification**  
Non-normative; availability risk; Provider conduct.

---

## REM-07-505 — Write delay remains possible

**Source**  
Section 75: “A provider may still” delay writes.

**Requirement**  
**Non-normative Risk Statement:** a Provider may still delay writes despite cryptographic verification.

**Classification**  
Non-normative; timeliness risk; Provider conduct.

---

## REM-07-506 — Policy censorship remains possible

**Source**  
Section 75: “A provider may still” censor records under its policy.

**Requirement**  
**Non-normative Risk Statement:** a Provider may still censor Relay Records under its policy despite cryptographic verification.

**Classification**  
Non-normative; moderation risk; Provider policy.

---

## REM-07-507 — Unreplicated-data loss remains possible

**Source**  
Section 75: “A provider may still” lose unreplicated data.

**Requirement**  
**Non-normative Risk Statement:** a Provider may still lose unreplicated data despite cryptographic verification.

**Classification**  
Non-normative; durability risk; replication.

---

## REM-07-508 — Unauthorised-copy retention remains possible

**Source**  
Section 75: “A provider may still” retain unauthorised copies.

**Requirement**  
**Non-normative Risk Statement:** a Provider may still retain unauthorised copies despite cryptographic verification.

**Classification**  
Non-normative; privacy risk; data retention.

---

## REM-07-509 — Legal-compliance misrepresentation remains possible

**Source**  
Section 75: “A provider may still” misrepresent legal compliance.

**Requirement**  
**Non-normative Risk Statement:** a Provider may still misrepresent legal compliance despite cryptographic verification.

**Classification**  
Non-normative; compliance risk; Provider claim.

---

## REM-07-510 — Primary cryptographic protection is bounded

**Source**  
Section 75: “Cryptographic verification primarily protects against undetected alteration and false continuity claims.”

**Requirement**  
An implementation MUST describe cryptographic verification primarily as protection against undetected alteration and false continuity claims.

**Classification**  
Verification guarantee; integrity; continuity evidence.

---

## REM-07-511 — Availability and privacy need additional safeguards

**Source**  
Section 75: “Availability and privacy require additional safeguards.”

**Requirement**  
An implementation MUST use safeguards beyond cryptographic verification to address availability and privacy.

**Classification**  
Security boundary; availability; privacy.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 71–75; Section 76 and later local-first requirements are excluded.
- The verification-receipt JSON and external anchoring systems remain non-normative examples.
- Provider residual risks remain qualified risk statements rather than invented protocol permissions.

## Numbering verification

- Previous endpoint: `REM-07-487`.
- Current range: `REM-07-488` through `REM-07-511`.
- Twenty-four identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- Receipt semantics, anchoring optionality, Transparency Log scope, consensus boundaries and each residual Provider risk remain independently traceable.
- The “not an eternal guarantee”, “optional” and “primarily protects” qualifications remain explicit.

## Normative-language verification

- Verification receipts and external anchoring remain optional.
- Relay remains neutral among external anchoring infrastructures.
- Global consensus is not required for ordinary Repository events.
- Cryptographic verification is not presented as eliminating Provider trust.

## Non-normative and qualification verification

- Example receipt fields and possible anchoring systems remain non-normative.
- Transparency-log benefits and residual Provider risks remain non-normative analysis.
- Availability and privacy remain outside the complete protection offered by cryptographic integrity alone.

## Editorial verification

- No external anchoring system is selected or privileged.
- No eternal-truth guarantee is inferred from a verification receipt.
- Signed identity authority remains an alternative to global network consensus for the scoped authority and continuity questions.
