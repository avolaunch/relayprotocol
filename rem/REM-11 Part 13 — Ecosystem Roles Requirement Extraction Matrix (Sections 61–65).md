# REM-11 Part 13 — Ecosystem Roles Requirement Extraction Matrix (Sections 61–65)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 61–65 of `design-notes/11-ecosystem-roles.md`.

The authoritative design source remains the sole normative source. This part continues the REM-11 sequence from `REM-11-237`.

---

## Extraction scope

This part covers Resolver, Backup Provider, Verifier, moderation and Schema Publisher role-confusion prohibitions.

Requirement identifiers continue at `REM-11-238`.

---

## REM-11-238 — Resolver returns verifiable identity information

**Source**  
Section 61 states that a Resolver returns verifiable identity information.

**Requirement**  
A Resolver **MUST** return verifiable identity information.

**Classification**  
Resolver; verifiable output; identity information.

---

## REM-11-239 — Resolver consultation does not create identity ownership

**Source**  
Section 61 states that a Resolver does not own or assign identity merely because Applications consult it.

**Requirement**  
A Resolver **MUST NOT** own or assign an identity merely because Applications consult it.

**Classification**  
Resolver; identity ownership; assignment prohibition.

---

## REM-11-240 — Backup Provider activation authority

**Source**  
Section 62 states that a Backup Provider must not serve canonical writes without valid activation or migration authority.

**Requirement**  
A Backup Provider **MUST NOT** begin serving canonical writes without valid activation or migration authority.

**Classification**  
Backup Provider; canonical writes; activation authority.

---

## REM-11-241 — Verifier signed-claim proof

**Source**  
Section 63 states that a Verifier may prove that a signed claim exists.

**Requirement**  
A Verifier **MAY** prove that a signed claim exists.

**Classification**  
Verifier; signed claim; proof permission.

---

## REM-11-242 — Verification does not necessarily prove factual correctness

**Source**  
Section 63 states that existence of a signed claim does not necessarily prove factual correctness.

**Requirement**  
Verification that a signed claim exists **MUST NOT** be treated as necessarily proving that the claim is factually correct.

**Classification**  
Verifier; factual truth; qualification.

---

## REM-11-243 — Policy-based Record hiding permission

**Source**  
Section 64 states that an Application or Label Provider may hide a valid Record.

**Requirement**  
An Application or Moderation Label Provider **MAY** hide a valid Record under its policy.

**Classification**  
Application; Moderation Label Provider; policy action.

---

## REM-11-244 — Policy violation is not cryptographic invalidity

**Source**  
Section 64 states that a policy-violating Record must not be presented as cryptographically invalid merely for that reason.

**Requirement**  
An Application or Moderation Label Provider **MUST NOT** present a Record as cryptographically invalid merely because it violates a policy.

**Classification**  
Moderation; protocol validity; prohibition.

---

## REM-11-245 — Schema Publisher format definition

**Source**  
Section 65 states that a Schema Publisher may define a format.

**Requirement**  
A Schema Publisher **MAY** define a Record format.

**Classification**  
Schema Publisher; format definition; permission.

---

## REM-11-246 — Schema format does not create Record ownership

**Source**  
Section 65 states that the Schema Publisher does not own Records encoded in its format.

**Requirement**  
A Schema Publisher **MUST NOT** own Records merely because they are encoded in a format it defined.

**Classification**  
Schema Publisher; Record ownership; prohibition.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 61–65; Section 66 and later AI-processing requirements are excluded.
- No Resolver Registry, activation mechanism, truth framework, moderation policy or Schema format is selected.
- Each prohibited role confusion remains independently traceable.

## Numbering verification

- Previous endpoint: `REM-11-237`.
- Current range: `REM-11-238` through `REM-11-246`.
- Nine identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- Resolver, Backup Provider, Verifier, Moderation Label Provider and Schema Publisher boundaries remain represented.
- Permitted actions remain separate from the authority they do not confer.

## Normative-language verification

- Resolver consultation does not create identity ownership or assignment.
- Backup custody cannot activate canonical writes without authority.
- Signed-claim existence does not necessarily prove factual correctness.
- Policy invalidity does not become cryptographic invalidity.
- Schema definition does not create ownership of encoded Records.

## Non-normative verification

- No illustrative identifier, claim, policy or Schema is standardised.

## Editorial verification

- “Does not necessarily” retains its qualification rather than becoming an absolute truth claim.
- Policy-based hiding remains permitted without weakening protocol-validity distinctions.
- Activation-or-migration authority remains explicit.
