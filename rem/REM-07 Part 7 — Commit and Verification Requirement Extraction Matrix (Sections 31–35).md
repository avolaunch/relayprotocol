# REM-07 Part 7 — Commit and Verification Requirement Extraction Matrix (Sections 31–35)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 31–35 of `design-notes/07-commit-and-verification-model.md`.

The authoritative design source remains the sole normative source. This part continues the verified REM-07 sequence from `REM-07-257`.

---

## Extraction scope

This part covers Sections 31–35: key-revocation effects, Commit acceptance and rejection, stale-head rejection and batch Commits.

Requirement identifiers continue at `REM-07-258`.

---

# 31. Key revocation effects

## REM-07-258 — Prospective revocation support

**Source**  
Section 31: “A revocation may be: Prospective”.

**Requirement**  
Relay MAY support prospective key revocation.

**Classification**  
Key lifecycle; prospective revocation; protocol capability.

---

## REM-07-259 — Prospectively revoked key invalid for future Commits

**Source**  
Section 31: under Prospective revocation, “The key becomes invalid for future commits.”

**Requirement**  
A prospectively revoked key MUST be invalid for future Commits after the revocation takes effect.

**Classification**  
Key revocation; future authority; Commit validity.

---

## REM-07-260 — Earlier valid Commits remain valid

**Source**  
Section 31: under Prospective revocation, “Earlier valid commits remain valid.”

**Requirement**  
A prospective key revocation MUST NOT invalidate Commits that were valid before the revocation took effect.

**Classification**  
Historical validity; prospective revocation; non-retroactivity.

---

## REM-07-261 — Retroactive compromise declaration support

**Source**  
Section 31 defines a “Retroactive compromise declaration”.

**Requirement**  
Relay MAY support a Controller declaration that a signing key was compromised retroactively from a specified point.

**Classification**  
Key compromise; Controller declaration; recovery.

---

## REM-07-262 — Post-compromise Commits may be unauthorised

**Source**  
Section 31: the Controller declares “that commits after a specified point may be unauthorised.”

**Requirement**  
A retroactive compromise declaration MAY identify Commits after a specified point as potentially unauthorised.

**Classification**  
Compromise scope; Commit validity; uncertainty preservation.

---

## REM-07-263 — Retroactive compromise requires explicit resolution

**Source**  
Section 31: retroactive compromise creates “a potential repository fork or recovery event requiring explicit resolution.”

**Requirement**  
A Repository fork or recovery event created by retroactive compromise MUST be resolved explicitly.

**Classification**  
Fork handling; recovery; explicit resolution.

---

## REM-07-264 — No silent historical rewrite

**Source**  
Section 31: “Retroactive invalidation must not silently rewrite history.”

**Requirement**  
Retroactive key invalidation MUST NOT silently rewrite Relay Repository history.

**Classification**  
History integrity; compromise response; transparency.

---

# 32. Commit acceptance

## REM-07-265 — Repository-identity validation

**Source**  
Section 32: a Provider accepts a Commit only after validating repository identity.

**Requirement**  
Before accepting a Commit, a Provider MUST validate the Repository identity.

**Classification**  
Pre-acceptance validation; repository binding; Commit acceptance.

---

## REM-07-266 — Expected-previous-Commit validation

**Source**  
Section 32: a Provider accepts a Commit only after validating expected previous commit.

**Requirement**  
Before accepting a Commit, a Provider MUST validate the expected previous Commit.

**Classification**  
Pre-acceptance validation; history continuity; Commit acceptance.

---

## REM-07-267 — Operation-structure validation

**Source**  
Section 32: a Provider accepts a Commit only after validating operation structure.

**Requirement**  
Before accepting a Commit, a Provider MUST validate the Operation structure.

**Classification**  
Pre-acceptance validation; structural validity; Commit acceptance.

---

## REM-07-268 — Schema-rule validation

**Source**  
Section 32: a Provider accepts a Commit only after validating schema rules.

**Requirement**  
Before accepting a Commit, a Provider MUST validate the applicable Schema rules.

**Classification**  
Pre-acceptance validation; schema validity; Commit acceptance.

---

## REM-07-269 — Authorisation validation

**Source**  
Section 32: a Provider accepts a Commit only after validating authorisation.

**Requirement**  
Before accepting a Commit, a Provider MUST validate the Commit authorisation.

**Classification**  
Pre-acceptance validation; authority validity; Commit acceptance.

---

## REM-07-270 — Key-validity validation

**Source**  
Section 32: a Provider accepts a Commit only after validating key validity.

**Requirement**  
Before accepting a Commit, a Provider MUST validate the signing-key validity.

**Classification**  
Pre-acceptance validation; key lifecycle; Commit acceptance.

---

## REM-07-271 — Permission-Grant validation

**Source**  
Section 32: a Provider accepts a Commit only after validating Permission Grant validity.

**Requirement**  
Before accepting a Commit, a Provider MUST validate the applicable Permission Grant validity.

**Classification**  
Pre-acceptance validation; delegated authority; Commit acceptance.

---

## REM-07-272 — State-constraint validation

**Source**  
Section 32: a Provider accepts a Commit only after validating state constraints.

**Requirement**  
Before accepting a Commit, a Provider MUST validate the applicable state constraints.

**Classification**  
Pre-acceptance validation; state validity; Commit acceptance.

---

## REM-07-273 — Resulting-State-Root validation

**Source**  
Section 32: a Provider accepts a Commit only after validating resulting state root.

**Requirement**  
Before accepting a Commit, a Provider MUST validate the resulting Repository State Root.

**Classification**  
Pre-acceptance validation; state integrity; Commit acceptance.

---

## REM-07-274 — Signature validation

**Source**  
Section 32: a Provider accepts a Commit only after validating signature.

**Requirement**  
Before accepting a Commit, a Provider MUST validate the Commit Signature.

**Classification**  
Pre-acceptance validation; signature validity; Commit acceptance.

---

## REM-07-275 — Acceptance advances Repository Head

**Source**  
Section 32: “Acceptance moves the Repository Head to the new Commit Identifier.”

**Requirement**  
Commit acceptance MUST move the Repository Head to the accepted Commit Identifier.

**Classification**  
Canonical state transition; Repository Head; Commit acceptance.

---

# 33. Commit rejection

## REM-07-276 — Rejected Commit cannot alter canonical state

**Source**  
Section 33: “A rejected commit must not alter canonical repository state.”

**Requirement**  
A rejected Commit MUST NOT alter canonical Relay Repository state.

**Classification**  
Rejection invariant; canonical state; atomicity.

---

## REM-07-277 — Commit-rejection reasons are non-normative

**Source**  
Section 33 lists invalid signature, unknown Repository, stale Head, invalid Schema, denied permission, revoked grant, Record conflicts or absence, used Record Key, invalid State Root, unsupported version and Provider policy as possible reasons.

**Requirement**  
**Non-normative Example:** Commit rejection may report signature, Repository, stale-Head, Schema, permission, grant, Record, State Root, protocol-version or Provider-policy failures.

**Classification**  
Non-normative; illustrative rejection classes; error reporting.

---

## REM-07-278 — Protocol and policy failures remain distinguishable

**Source**  
Section 33: “The response should distinguish protocol failure from provider policy where safe.”

**Requirement**  
A Commit-rejection response SHOULD distinguish protocol failure from Provider-policy rejection where doing so is safe.

**Classification**  
Recommended error distinction; policy boundary; safety qualification.

---

# 34. Stale-head rejection

## REM-07-279 — No automatic stale-head acceptance

**Source**  
Section 34: “A commit prepared against an earlier Repository Head must not be accepted automatically.”

**Requirement**  
A Commit prepared against an earlier Repository Head MUST NOT be accepted automatically.

**Classification**  
Stale-head protection; optimistic concurrency; canonical state.

---

## REM-07-280 — Stale-head example is non-normative

**Source**  
Section 34 illustrates an Application expecting Head B while the Repository is already at Head C.

**Requirement**  
**Non-normative Example:** an Application may submit against Head B after the Repository has advanced to Head C.

**Classification**  
Non-normative; illustrative stale state; concurrency.

---

## REM-07-281 — Application responds to stale Head

**Source**  
Section 34 requires the Application to refresh state, reconstruct the Operation, merge where appropriate, or request conflict resolution.

**Requirement**  
After stale-head rejection, the Application MUST refresh Repository state and then reconstruct the Operation, merge changes where appropriate, or request conflict resolution before resubmission.

**Classification**  
Stale-head recovery; Application behaviour; conflict handling.

**Notes**  
The alternatives remain disjunctive; merging is qualified by appropriateness.

---

## REM-07-282 — Stale-head protection prevents silent overwrite

**Source**  
Section 34: “This prevents silent overwriting.”

**Requirement**  
Stale-head handling MUST prevent silent overwriting of newer canonical Repository state.

**Classification**  
Concurrency invariant; overwrite prevention; state integrity.

---

# 35. Batch commits

## REM-07-283 — Batch Commit permission

**Source**  
Section 35: “A commit may contain several operations.”

**Requirement**  
A Relay Commit MAY contain several Operations.

**Classification**  
Batching permission; Commit structure; atomic workflow.

---

## REM-07-284 — Batching benefits are non-normative

**Source**  
Section 35 lists atomic workflows, performance, consistency and reduced signing overhead as possible benefits.

**Requirement**  
**Non-normative Example:** batching may improve atomic workflows, performance, consistency or signing overhead.

**Classification**  
Non-normative; illustrative benefits; batching.

---

## REM-07-285 — Large-Commit drawbacks are non-normative

**Source**  
Section 35 notes that very large Commits may make failure handling, audit review and synchronisation harder.

**Requirement**  
**Non-normative Example:** very large Commits may complicate failure handling, audit review or synchronisation.

**Classification**  
Non-normative; illustrative trade-offs; Commit size.

---

## REM-07-286 — No one-Operation requirement

**Source**  
Section 35: “Relay should not require one operation per commit...”

**Requirement**  
Relay SHOULD NOT require exactly one Operation per Commit.

**Classification**  
Batching flexibility; protocol design; Commit structure.

---

## REM-07-287 — No unbounded Commit size

**Source**  
Section 35: Relay should not “permit unbounded commit size.”

**Requirement**  
Relay SHOULD NOT permit unbounded Commit size.

**Classification**  
Resource safety; Commit limits; implementation resilience.

---

## REM-07-288 — Reasonable Provider limits

**Source**  
Section 35: “Providers may define reasonable limits.”

**Requirement**  
Providers MAY define reasonable Commit-size or Operation-count limits.

**Classification**  
Provider policy; resource limits; reasonableness qualification.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 31–35; Section 36 and later system-generated Commit requirements are excluded.
- Rejection codes, stale-head values and batching trade-offs remain illustrative.

## Numbering verification

- Previous endpoint: `REM-07-257`.
- Current range: `REM-07-258` through `REM-07-288`.
- Thirty-one identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All ten pre-acceptance checks remain independently traceable.
- Safety, appropriateness, prospective and retroactive qualifications remain explicit.

## Normative-language verification

- Prospective and retroactive revocation remain distinct.
- Historical validity is not silently erased.
- Commit acceptance remains conditional on every listed validation class.
- Rejected and stale-head Commits cannot change canonical state.
- Stale-head recovery alternatives remain disjunctive.
- Batching remains optional and unbounded size remains discouraged.

## Non-normative verification

- Rejection codes, stale-head examples and batching trade-offs remain non-normative.
- No fixed Commit-size limit is invented.

## Editorial verification

- Retroactive compromise creates an explicit fork or recovery process rather than rewritten history.
- Acceptance advances the Repository Head only after complete validation.
- Protocol-invalid and policy-rejected outcomes remain distinguishable where safe.
