# REM-14 Part 23 — Conformance Testing Requirement Extraction Matrix (Sections 111–115)

## Document status

**Canonical editorial extraction**

This document extracts the Conformance Invariants from Section 111 and accounts for the unresolved design questions in Sections 112–115 of `design-notes/14-conformance-testing-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-14 sequence from `REM-14-180`.

---

## Extraction scope

This part covers fifteen Conformance Invariants and four unresolved questions concerning profile boundaries, production testing, certification authority and result expiry.

Requirement identifiers continue at `REM-14-181`.

---

## REM-14-181 — Claim scope invariant

**Source**  
Section 111 states Conformance Invariant 1.

**Requirement**  
A conformance claim **MUST** apply only to the specified role, profile and Relay version.

**Classification**  
Conformance invariant; claim scope; role; profile; Relay version.

---

## REM-14-182 — Self-declaration independence invariant

**Source**  
Section 111 states Conformance Invariant 2.

**Requirement**  
Self-declaration **MUST NOT** be treated as equivalent to independent verification.

**Classification**  
Conformance invariant; self-declaration; independent verification; prohibition.

---

## REM-14-183 — Observable behaviour invariant

**Source**  
Section 111 states Conformance Invariant 3.

**Requirement**  
Observable behaviour **MUST** take precedence over marketing language.

**Classification**  
Conformance invariant; observable behaviour; marketing language; precedence.

---

## REM-14-184 — No unrelated-profile implication invariant

**Source**  
Section 111 states Conformance Invariant 4.

**Requirement**  
Passing one conformance profile **MUST NOT** imply passing unrelated profiles.

**Classification**  
Conformance invariant; profile; unrelated profile; implication; prohibition.

---

## REM-14-185 — Unknown-Schema round-trip invariant

**Source**  
Section 111 states Conformance Invariant 5.

**Requirement**  
Unknown-Schema preservation **MUST** be tested through actual round trips.

**Classification**  
Conformance invariant; unknown Schema; preservation; round trip.

---

## REM-14-186 — Operational migration invariant

**Source**  
Section 111 states Conformance Invariant 6.

**Requirement**  
Migration conformance **MUST** require operational continuity, not only data download.

**Classification**  
Conformance invariant; migration; operational continuity; data download.

---

## REM-14-187 — Application revocation and replacement invariant

**Source**  
Section 111 states Conformance Invariant 7.

**Requirement**  
Application conformance **MUST** require correct revocation and replacement behaviour.

**Classification**  
Conformance invariant; Application; revocation; replacement.

---

## REM-14-188 — Resolver verification invariant

**Source**  
Section 111 states Conformance Invariant 8.

**Requirement**  
Resolver conformance **MUST** require independently verifiable output.

**Classification**  
Conformance invariant; Resolver; independent verification; output.

---

## REM-14-189 — Failure-behaviour invariant

**Source**  
Section 111 states Conformance Invariant 9.

**Requirement**  
Failure behaviour **MUST** be part of conformance.

**Classification**  
Conformance invariant; failure behaviour; conformance scope.

---

## REM-14-190 — Skipped and unsupported requirement disclosure invariant

**Source**  
Section 111 states Conformance Invariant 10.

**Requirement**  
A conformance report **MUST** disclose skipped and unsupported requirements.

**Classification**  
Conformance invariant; report; skipped requirement; unsupported requirement; disclosure.

---

## REM-14-191 — Material-change invalidation invariant

**Source**  
Section 111 states Conformance Invariant 11.

**Requirement**  
Material implementation changes **MAY** invalidate earlier conformance results.

**Classification**  
Conformance invariant; material change; earlier result; invalidation; permission.

---

## REM-14-192 — Reference-implementation boundary invariant

**Source**  
Section 111 states Conformance Invariant 12.

**Requirement**  
The reference implementation **MUST NOT** define conformance beyond the specification.

**Classification**  
Conformance invariant; reference implementation; specification; definition boundary; prohibition.

---

## REM-14-193 — Certification authority invariant

**Source**  
Section 111 states Conformance Invariant 13.

**Requirement**  
Certification **MUST NOT** confer ownership of or authority over user Identities.

**Classification**  
Conformance invariant; certification; ownership; authority; user Identity; prohibition.

---

## REM-14-194 — No real-user-data access invariant

**Source**  
Section 111 states Conformance Invariant 14.

**Requirement**  
Conformance tests **MUST NOT** require access to real user data.

**Classification**  
Conformance invariant; test; real user data; prohibition.

---

## REM-14-195 — Correctable false-claim invariant

**Source**  
Section 111 states Conformance Invariant 15.

**Requirement**  
False compliance claims **MUST** be correctable without harming hosted Identities.

**Classification**  
Conformance invariant; false claim; correction; hosted Identity; harm prevention.

---

# Consolidation and de-duplication record

No invariant was merged or omitted. Each of the fifteen source invariants remains independently traceable.

---

# Non-normative material accounting

The capability names and possible certification arrangements in the open questions remain candidate subject matter only.

---

# Open-question and provisional accounting

### Section 112 — Profile boundaries

It remains unresolved which exact capabilities define Repository Core, Editing Client, Full Relay Provider and Full Relay Client. No profile boundary or capability list is selected.

### Section 113 — Mandatory production testing

It remains unresolved which tests may run only in a sandbox and which must be demonstrated against production behaviour. No environment allocation is selected.

### Section 114 — Certification authority

It remains unresolved whether certification should be performed by one foundation, multiple accredited testers, community review, automated public infrastructure or a combination. No authority or accreditation model is selected.

### Section 115 — Conformance expiry

It remains unresolved how long test results remain current before retesting is required. No duration or trigger threshold is selected.

---

# Editorial QA record

## Scope verification

- Section 111's fifteen invariants are extracted individually.
- Sections 112–115 remain unresolved and receive no requirement identifier.

## Numbering verification

- Previous endpoint: `REM-14-180`.
- Current range: `REM-14-181` through `REM-14-195`.
- The sequence is continuous and unique.

## Traceability verification

- Every invariant cites Section 111 and its source invariant number.
- Every open question has an explicit accounting subsection.
- The design note remains the authoritative source.

## Normative-language verification

- All invariant obligations and prohibitions retain **MUST**, **MUST NOT** or **MAY**.
- No open question is converted into required behaviour.

## Non-normative verification

- Candidate profiles, environments and certification arrangements remain non-normative.

## Editorial verification

- Profile scope, independent verification, operational migration, failure behaviour and Identity protection remain explicit.
