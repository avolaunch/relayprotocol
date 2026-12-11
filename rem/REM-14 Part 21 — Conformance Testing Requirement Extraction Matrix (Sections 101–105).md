# REM-14 Part 21 — Conformance Testing Requirement Extraction Matrix (Sections 101–105)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 101–105 of `design-notes/14-conformance-testing-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-14 sequence from `REM-14-162`.

---

## Extraction scope

This part covers regression and surveillance testing, incident review, claim withdrawal and the end-to-end continuity scenario.

Requirement identifiers continue at `REM-14-163`.

---

## REM-14-163 — Regression-test execution

**Source**  
Section 101 defines the associated conformance requirement, scenario boundary or decision.

**Requirement**  
Every bug fix or feature change **SHOULD** run the relevant automated tests.

**Classification**  
Conformance lifecycle; regression testing; bug fix; feature change; automated test.

---

## REM-14-164 — No silent requirement regression

**Source**  
Section 101 defines the associated conformance requirement, scenario boundary or decision.

**Requirement**  
A previously passed requirement **MUST NOT** regress silently.

**Classification**  
Conformance lifecycle; passed requirement; regression; silence; prohibition.

---

## REM-14-165 — Periodic production surveillance testing

**Source**  
Section 102 defines the associated conformance requirement, scenario boundary or decision.

**Requirement**  
Certification programmes **MAY** perform periodic limited tests against production behaviour.

**Classification**  
Conformance lifecycle; certification; surveillance testing; production behaviour; permission.

---

## REM-14-166 — Surveillance-test examples are non-normative

**Source**  
Section 102 defines the associated conformance requirement, scenario boundary or decision.

**Requirement**  
**Non-normative Examples:** surveillance testing may include export verification, migration initiation, Resolver correctness, Manifest validity or revocation enforcement.

**Classification**  
Non-normative; surveillance test; export; migration; Resolver; Manifest; revocation.

---

## REM-14-167 — No real user data in surveillance tests

**Source**  
Section 102 defines the associated conformance requirement, scenario boundary or decision.

**Requirement**  
Surveillance tests **MUST NOT** use or risk real user data.

**Classification**  
Conformance lifecycle; surveillance testing; user data; prohibition.

---

## REM-14-168 — Incident-triggered review actions

**Source**  
Section 103 defines the associated conformance requirement, scenario boundary or decision.

**Requirement**  
A serious incident **MAY** trigger focused retesting, temporary certification suspension, a public status update or a remediation deadline.

**Classification**  
Conformance lifecycle; incident; retesting; certification suspension; status; remediation; permission.

---

## REM-14-169 — Incident-review profile scope

**Source**  
Section 103 defines the associated conformance requirement, scenario boundary or decision.

**Requirement**  
An incident-triggered review **SHOULD** remain limited to the affected profiles unless broader risk is established.

**Classification**  
Conformance lifecycle; incident review; profile scope; broader risk; qualification.

---

## REM-14-170 — Voluntary conformance withdrawal

**Source**  
Section 104 defines the associated conformance requirement, scenario boundary or decision.

**Requirement**  
An operator **MAY** voluntarily withdraw a conformance claim.

**Classification**  
Conformance lifecycle; operator; claim withdrawal; permission.

---

## REM-14-171 — Withdrawal actions

**Source**  
Section 104 defines the associated conformance requirement, scenario boundary or decision.

**Requirement**  
An operator withdrawing a conformance claim **SHOULD** update its Manifest, stop displaying the badge, disclose affected profiles and preserve user migration rights.

**Classification**  
Conformance lifecycle; withdrawal; Manifest; badge; profile; migration right.

---

## REM-14-172 — End-to-end continuity test priority

**Source**  
Section 105 defines the associated conformance requirement, scenario boundary or decision.

**Requirement**  
The strongest Relay v0.1 conformance scenario **SHOULD** test the complete continuity promise.

**Classification**  
Reference scenario; end-to-end test; Relay v0.1; continuity; priority.

---

## REM-14-173 — End-to-end continuity scenario is non-normative

**Source**  
Section 105 defines the associated conformance requirement, scenario boundary or decision.

**Requirement**  
**Non-normative Scenario:** Alice creates an Identity and canonical state at Provider A through Application A, replaces it with Application B, revokes Application A, migrates to Provider B, refreshes stale resolution and resumes Events without duplication or gap while identifiers, history, Relationships, extensions and Blob integrity remain continuous.

**Classification**  
Non-normative; Alice; Provider A; Provider B; Application replacement; revocation; migration; Resolver; Event; continuity.

---

## REM-14-174 — Successful independent continuity demonstration

**Source**  
Section 105 defines the associated conformance requirement, scenario boundary or decision.

**Requirement**  
If the complete continuity scenario succeeds between independently implemented systems, the core Relay proposition **MUST** be treated as demonstrated.

**Classification**  
Reference scenario; independent implementation; continuity; core Relay proposition; demonstration.

---

# Consolidation and de-duplication record

No duplicate requirement was merged in this part.

Closely related procedural steps remain consolidated where they form one source outcome. Independent claim, evidence, continuity and authority effects remain separately traceable.

---

# Non-normative material accounting

Illustrative scenarios, actor names, test values and possible surveillance or interoperability examples remain explicitly non-normative or contextual and create no independent requirement.

The detailed Alice scenario remains a non-normative end-to-end fixture. Its literal actors and sequencing do not create additional protocol requirements.

---

# Open-question and provisional accounting

No open question is answered by implication, and no provisional decision is promoted beyond the status stated in the source.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 101–105.
- Every normative effect, explicit example, open question and provisional marker in scope remains represented or accounted for.

## Numbering verification

- Previous endpoint: `REM-14-162`.
- Current range: `REM-14-163` through `REM-14-174`.
- The sequence is continuous and unique.

## Traceability verification

- Every numbered entry names its source section.
- All source sections are represented through requirements or explicit accounting.
- The design note remains the authoritative source.

## Normative-language verification

- Mandatory, recommended, prohibited and permissive effects retain **MUST**, **SHOULD**, **MUST NOT**, **SHOULD NOT** and **MAY**.
- Conditional and scope qualifications remain explicit.
- No example or open question becomes a settled requirement.

## Non-normative verification

- Scenario actors, literal values and candidate options remain illustrative.
- No implementation mechanism is selected without source authority.

## Editorial verification

- Conformance remains profile-scoped, independently verifiable and continuity-oriented.
- Certification and governance create no ownership of user Identity or authority.
