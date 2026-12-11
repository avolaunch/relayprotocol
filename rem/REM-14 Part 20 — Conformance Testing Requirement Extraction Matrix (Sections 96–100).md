# REM-14 Part 20 — Conformance Testing Requirement Extraction Matrix (Sections 96–100)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 96–100 of `design-notes/14-conformance-testing-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-14 sequence from `REM-14-153`.

---

## Extraction scope

This part covers conformance badges, trust labels, false claims, initial validation and routine retesting.

Requirement identifiers continue at `REM-14-154`.

---

## REM-14-154 — Profile-scoped conformance badge

**Source**  
Section 96 defines the associated conformance condition, evidence boundary or lifecycle outcome.

**Requirement**  
A Provider or Application **MAY** display a conformance badge only for the exact tested profile.

**Classification**  
Certification claim; Provider; Application; badge; tested profile; permission.

---

## REM-14-155 — Badge report linkage

**Source**  
Section 96 defines the associated conformance condition, evidence boundary or lifecycle outcome.

**Requirement**  
A conformance badge **SHOULD** link to or reference the test report.

**Classification**  
Certification claim; badge; test report; linkage.

---

## REM-14-156 — Conformance badge example is non-normative

**Source**  
Section 96 defines the associated conformance condition, evidence boundary or lifecycle outcome.

**Requirement**  
**Non-normative Example:** a badge may identify Relay v0.1, the Editing Client profile and Independently Verified validation.

**Classification**  
Non-normative; badge; Relay version; Editing Client; independent verification.

---

## REM-14-157 — Avoid undefined trust labels

**Source**  
Section 97 defines the associated conformance condition, evidence boundary or lifecycle outcome.

**Requirement**  
Relay **SHOULD** avoid vague labels such as “Safe”, “Trusted”, “Approved” or “Official” unless their exact criteria are defined.

**Classification**  
Certification claim; trust label; criteria; recommendation.

---

## REM-14-158 — Conformance is not general trustworthiness

**Source**  
Section 97 defines the associated conformance condition, evidence boundary or lifecycle outcome.

**Requirement**  
Protocol conformance **MUST NOT** be treated as general trustworthiness.

**Classification**  
Certification claim; protocol conformance; trustworthiness; prohibition.

---

## REM-14-159 — Consequences for materially false claims

**Source**  
Section 98 defines the associated conformance condition, evidence boundary or lifecycle outcome.

**Requirement**  
An implementation making materially false conformance claims **MAY** face removal from official directories, revoked certification, public correction, a retesting requirement or governance action.

**Classification**  
False claim; directory; certification; correction; retesting; governance; permission.

---

## REM-14-160 — False-claim action does not terminate Identity

**Source**  
Section 98 defines the associated conformance condition, evidence boundary or lifecycle outcome.

**Requirement**  
Action responding to a materially false conformance claim **MUST NOT**, by itself, terminate user Identities hosted by the implementation.

**Classification**  
False claim; governance action; user Identity; termination; prohibition.

---

## REM-14-161 — Validation before formal claim

**Source**  
Section 99 defines the associated conformance condition, evidence boundary or lifecycle outcome.

**Requirement**  
An implementation **MUST** complete testing before making a formal compliance claim.

**Classification**  
Conformance lifecycle; initial validation; testing; formal claim.

---

## REM-14-162 — Routine retesting conditions

**Source**  
Section 100 defines the associated conformance condition, evidence boundary or lifecycle outcome.

**Requirement**  
Retesting **MAY** occur on a schedule, after major releases, after material infrastructure changes, after security incidents or after failed interoperability reports.

**Classification**  
Conformance lifecycle; retesting; schedule; release; infrastructure; incident; interoperability report; permission.

---

# Consolidation and de-duplication record

No duplicate requirement was merged in this part.

Distinct claim, evidence, failure and lifecycle effects remain separately traceable. Closely related effects remain consolidated only where the source supplies one shared condition.

---

# Non-normative material accounting

Illustrative badge and report values, plugfest scenarios, actor labels and example failure inputs remain explicitly non-normative or contextual. They create no independent protocol requirement.

---

# Open-question and provisional accounting

Sections 96–100 contain no explicit open design question and no explicit provisional marker.

No badge design, registry operator, expiry duration, certification authority, penalty procedure or implementation technology is selected.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 96–100.
- Every normative effect and explicit illustrative item in those sections remains represented or accounted for.

## Numbering verification

- Previous endpoint: `REM-14-153`.
- Current range: `REM-14-154` through `REM-14-162`.
- The sequence is continuous and unique.

## Traceability verification

- Every requirement names its source section.
- All five source sections are represented.
- The design note remains the authoritative source.

## Normative-language verification

- All source mandatory, recommended, prohibited and permissive effects retain **MUST**, **SHOULD**, **MUST NOT**, **SHOULD NOT** and **MAY**.
- Conditional and evidence-based qualifications remain explicit.
- No example value becomes a protocol-wide default.

## Non-normative verification

- Literal report, badge and scenario values remain illustrative.
- No example actor or date becomes mandatory.

## Editorial verification

- Conformance remains profile-scoped and evidence-bound.
- Certification and governance effects do not create Identity termination authority.
- Interoperability remains independent of a single implementation or registry.
