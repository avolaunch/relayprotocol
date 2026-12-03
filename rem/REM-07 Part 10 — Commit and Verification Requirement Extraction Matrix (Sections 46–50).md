# REM-07 Part 10 — Commit and Verification Requirement Extraction Matrix (Sections 46–50)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 46–50 of `design-notes/07-commit-and-verification-model.md`.

The authoritative design source remains the sole normative source. This part continues the verified REM-07 sequence from `REM-07-345`.

---

## Extraction scope

This part covers Sections 46–50: multiple Witnesses, Provider equivocation, Forks, valid-looking Forks and Fork detection.

Requirement identifiers continue at `REM-07-346`.

---

# 46. Multiple witnesses

## REM-07-346 — Multiple independent Witnesses permitted

**Source**  
Section 46: “A user may choose several independent witnesses.”

**Requirement**  
A user MAY choose several independent Witnesses.

**Classification**  
Witness choice; redundancy; user autonomy.

---

## REM-07-347 — Multiple-Witness benefits are non-normative

**Source**  
Section 46 states that multiple Witnesses reduce dependence on one Provider, registry, jurisdiction or technical implementation.

**Requirement**  
**Non-normative Example:** several independent Witnesses may reduce dependence on one Provider, registry, jurisdiction or implementation.

**Classification**  
Non-normative; illustrative resilience benefits; Witness plurality.

---

## REM-07-348 — Relay v0.1 permits witnessing

**Source**  
Section 46: “Relay v0.1 should permit witnessing...”

**Requirement**  
Relay v0.1 SHOULD permit Witness services and Witness statements.

**Classification**  
Recommended v0.1 capability; witnessing; independent verification.

---

## REM-07-349 — Ordinary validity does not require witnessing

**Source**  
Section 46: Relay v0.1 should permit witnessing “but not require it for ordinary repository validity.”

**Requirement**  
Relay v0.1 SHOULD NOT require Witness participation for ordinary Relay Repository validity.

**Classification**  
Validity boundary; optional witnessing; ordinary Repository.

---

# 47. Provider equivocation

## REM-07-350 — Provider equivocation definition

**Source**  
Section 47: “Equivocation occurs when a provider serves different canonical repository histories to different observers.”

**Requirement**  
Provider equivocation MUST be understood as serving different claimed canonical Repository histories to different observers.

**Classification**  
Core definition; Provider misbehaviour; split view.

---

## REM-07-351 — Equivocation example is non-normative

**Source**  
Section 47 illustrates Observer A seeing Head X while Observer B sees incompatible Head Y.

**Requirement**  
**Non-normative Example:** equivocation may appear when different observers receive incompatible Repository Heads.

**Classification**  
Non-normative; illustrative split view; Repository Head.

---

## REM-07-352 — Incompatible Heads may indicate hidden Fork

**Source**  
Section 47: “If X and Y cannot exist in one linear history, the provider may be serving a hidden fork.”

**Requirement**  
If two served Repository Heads cannot exist in one linear history, a verifier MAY treat them as evidence of a hidden Fork.

**Classification**  
Fork evidence; linear-history test; Provider equivocation.

---

## REM-07-353 — Witnesses and cross-checks expose equivocation

**Source**  
Section 47: “Witnesses and cross-checks can expose this.”

**Requirement**  
Witness statements and cross-checks MAY expose Provider equivocation.

**Classification**  
Detection capability; Witness evidence; cross-checking.

---

# 48. Fork

## REM-07-354 — Fork definition

**Source**  
Section 48: “A Fork occurs when two commits claim the same previous commit.”

**Requirement**  
A Fork MUST be identified when two distinct Commits claim the same previous Commit.

**Classification**  
Core definition; conflicting history; Commit ancestry.

---

## REM-07-355 — Fork diagram is non-normative

**Source**  
Section 48 illustrates Commits B and C both referencing Commit A.

**Requirement**  
**Non-normative Example:** a Fork may be illustrated by two sibling Commits that both reference the same predecessor.

**Classification**  
Non-normative; illustrative topology; Fork.

---

## REM-07-356 — Fork causes are non-normative

**Source**  
Section 48 lists concurrent writes, Provider error, offline activity, migration failure, compromised keys, malicious equivocation and stale-backup recovery as possible causes.

**Requirement**  
**Non-normative Example:** a Fork may result from concurrency, error, offline activity, migration failure, key compromise, equivocation or stale recovery.

**Classification**  
Non-normative; illustrative Fork causes; failure analysis.

---

## REM-07-357 — Fork detection required

**Source**  
Section 48: “A fork must be detected and surfaced.”

**Requirement**  
A Relay implementation MUST detect a Repository Fork.

**Classification**  
Fork handling; mandatory detection; history integrity.

---

## REM-07-358 — Fork surfacing required

**Source**  
Section 48: “A fork must be detected and surfaced.”

**Requirement**  
A Relay implementation MUST surface a detected Repository Fork.

**Classification**  
Fork transparency; mandatory disclosure; user awareness.

---

# 49. Valid-looking fork

## REM-07-359 — Both Fork branches may be cryptographically valid

**Source**  
Section 49: “Both branches may contain cryptographically valid signatures.”

**Requirement**  
Both branches of a Repository Fork MAY contain cryptographically valid signatures.

**Classification**  
Fork validity; signature evidence; canonical ambiguity.

---

## REM-07-360 — Cryptographic validity alone cannot select canonical branch

**Source**  
Section 49: “Cryptographic validity alone does not determine which branch is canonical.”

**Requirement**  
An implementation MUST NOT select a canonical Fork branch solely because that branch is cryptographically valid.

**Classification**  
Canonical-branch boundary; signature limits; Fork resolution.

---

## REM-07-361 — Fork resolution may use contextual authority

**Source**  
Section 49: “The resolution may depend on” authority, migration, revocation, activation, Controller or recovery context.

**Requirement**  
Fork resolution MAY depend on applicable authority and lifecycle context beyond cryptographic validity.

**Classification**  
Resolution permission; authority context; canonical branch.

---

## REM-07-362 — Fork-resolution factors are non-normative

**Source**  
Section 49 lists active authority, migration state, key revocation, Provider activation time, Controller decision and recovery policy as possible factors.

**Requirement**  
**Non-normative Example:** Fork resolution may consider active authority, migration state, key revocation, Provider activation, Controller decision or recovery policy.

**Classification**  
Non-normative; illustrative resolution factors; Fork.

---

# 50. Fork detection

## REM-07-363 — Fork-detection conditions

**Source**  
Section 50 detects a Fork from two distinct Commits for the same Repository referencing the same previous Commit where neither descends from the other.

**Requirement**  
A verifier MUST detect a Fork when two distinct Commits in the same Repository reference the same previous Commit and neither Commit descends from the other.

**Classification**  
Fork detection; ancestry test; Repository identity.

---

## REM-07-364 — Providers expose Fork status

**Source**  
Section 50: “Providers should expose fork status...”

**Requirement**  
Providers SHOULD expose detected Repository Fork status.

**Classification**  
Recommended disclosure; Provider transparency; Fork status.

---

## REM-07-365 — No silent branch selection

**Source**  
Section 50: Providers should expose status “rather than silently selecting one branch.”

**Requirement**  
Providers SHOULD NOT silently select one Fork branch without exposing the Fork.

**Classification**  
Canonical ambiguity; disclosure; Provider behaviour.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 46–50; Section 51 and later Fork-state requirements are excluded.
- Witness benefits, Fork diagrams, causes and resolution factors remain illustrative.

## Numbering verification

- Previous endpoint: `REM-07-345`.
- Current range: `REM-07-346` through `REM-07-365`.
- Twenty identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- Witness optionality, equivocation evidence, Fork conditions and Provider disclosure remain independently traceable.
- Same-Repository, shared-predecessor and non-descendance conditions remain explicit.

## Normative-language verification

- Witness selection remains `MAY`; v0.1 support remains `SHOULD`.
- Ordinary Repository validity does not require witnessing.
- Fork detection and surfacing remain mandatory.
- Cryptographic validity alone cannot select the canonical branch.
- Contextual resolution factors remain optional and non-exhaustive.
- Providers should expose Fork status and avoid silent branch selection.

## Non-normative verification

- Resilience benefits, split-view values, Fork diagrams, causes and resolution-factor lists remain non-normative.
- No Fork-resolution policy is selected.

## Editorial verification

- Equivocation remains a served-history inconsistency, not merely a Provider error label.
- A valid-looking Fork remains canonically ambiguous.
- Fork detection uses Repository identity and Commit ancestry.
