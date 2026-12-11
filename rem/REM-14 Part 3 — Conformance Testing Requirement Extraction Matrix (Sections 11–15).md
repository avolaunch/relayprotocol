# REM-14 Part 3 — Conformance Testing Requirement Extraction Matrix (Sections 11–15)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 11–15 of `design-notes/14-conformance-testing-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-14 sequence from `REM-14-029`.

---

## Extraction scope

This part covers independent verification, certification, continuous validation, official-suite composition and black-box testing.

Requirement identifiers continue at `REM-14-030`.

---

## REM-14-030 — Independently verified validation level

**Source**  
Section 11 defines the Independently verified validation level.

**Requirement**  
The Independently verified validation level **MUST** require a separate authorised or recognised tester to perform the conformance tests.

**Classification**  
Validation level; independent verification; authorised tester; recognised tester.

---

## REM-14-031 — Tester control independence

**Source**  
Section 11 states the expected control relationship between the tester and implementation operator.

**Requirement**  
An independent tester **SHOULD NOT** be controlled by the implementation operator.

**Classification**  
Independent verification; tester independence; operator control; recommendation.

---

## REM-14-032 — Independent test-report fields

**Source**  
Section 11 lists information that an independent verification report must identify.

**Requirement**  
An independent verification report **MUST** identify:

1. the test environment;
2. the production or staging target;
3. limitations;
4. failures;
5. retests; and
6. scope.

**Classification**  
Independent verification; test report; environment; target; limitations; failures; retests; scope.

---

## REM-14-033 — Certification evidence scope

**Source**  
Section 12 lists evidence and obligations that certification may include.

**Requirement**  
Certification **MAY** include:

1. automated conformance;
2. independent testing;
3. operational evidence;
4. security controls;
5. migration demonstration; and
6. ongoing compliance obligations.

**Classification**  
Certification; automated conformance; independent testing; operations; security; migration; ongoing compliance; permission.

---

## REM-14-034 — Certification boundary and governance

**Source**  
Section 12 distinguishes certification from protocol conformance and states how it may be introduced.

**Requirement**  
Certification **MUST** be treated as broader than protocol conformance and **MAY** be introduced through governance.

**Classification**  
Certification; protocol conformance; governance; scope boundary; permission.

---

## REM-14-035 — Certification-mark profile transparency

**Source**  
Section 12 prohibits a certification mark from concealing the exact profiles tested.

**Requirement**  
A certification mark **MUST NOT** conceal the exact profiles tested.

**Classification**  
Certification mark; profile transparency; tested scope; prohibition.

---

## REM-14-036 — Conformance may change

**Source**  
Section 13 lists changes after which conformance may change.

**Requirement**  
Conformance **MAY** change after:

1. software updates;
2. infrastructure changes;
3. new Provider policies;
4. key-management redesign;
5. migration changes;
6. API changes;
7. Schema changes; or
8. role expansion.

**Classification**  
Continuous validation; conformance change; software; infrastructure; policy; keys; migration; API; Schema; role.

---

## REM-14-037 — Continuous automated conformance

**Source**  
Section 13 recommends continuous automated conformance where practical.

**Requirement**  
Implementations **SHOULD** run automated conformance continuously where practical.

**Classification**  
Continuous validation; automated conformance; practicality qualification; recommendation.

---

## REM-14-038 — Official conformance-suite contents

**Source**  
Section 14 lists components that the official Relay Conformance Suite should include.

**Requirement**  
The official Relay Conformance Suite **SHOULD** include:

1. automated protocol tests;
2. interoperability fixtures;
3. reference identities;
4. reference repositories;
5. invalid test cases;
6. migration scenarios;
7. failure simulations;
8. security-boundary tests;
9. round-trip tests; and
10. manual review checklists.

**Classification**  
Conformance suite; protocol tests; interoperability; fixtures; invalid cases; migration; failure; security; round trip; manual review.

---

## REM-14-039 — Public-interface black-box testing

**Source**  
Section 15 states the primary black-box testing approach.

**Requirement**  
The primary conformance suite **SHOULD** test observable behaviour through public protocol interfaces.

**Classification**  
Black-box testing; observable behaviour; public interface; conformance suite.

---

## REM-14-040 — No internal-access requirement for primary testing

**Source**  
Section 15 lists internal access that a tester should not require.

**Requirement**  
A tester **SHOULD NOT** require:

1. source-code access;
2. database access;
3. Provider-admin access; or
4. knowledge of internal architecture.

**Classification**  
Black-box testing; source code; database; Provider administration; internal architecture; prohibition recommendation.

---

# Consolidation and de-duplication record

No duplicate requirement was merged in this part.

Independent tester control remains distinct from required report contents. Certification evidence remains distinct from its broader scope and governance path. Public-interface testing remains distinct from internal-access expectations.

---

# Non-normative material accounting

Sections 11–15 contain no separately identified example or scenario requiring a non-normative REM entry.

The listed report fields, evidence categories, change factors and suite components remain clauses of their associated requirements rather than independent requirements.

---

# Open-question and provisional accounting

Sections 11–15 contain no explicit open design question and no explicit provisional marker.

No certification authority, governance procedure, retest interval or continuous-validation frequency is selected.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 11–15; Section 16 and later white-box testing are excluded.
- Independent verification, certification, continuous validation, suite contents and black-box testing remain represented.

## Numbering verification

- Previous endpoint: `REM-14-029`.
- Current range: `REM-14-030` through `REM-14-040`.
- The sequence is continuous and unique.

## Traceability verification

- Every requirement names its source section.
- All five source sections are represented.
- The design note remains the authoritative source.

## Normative-language verification

- Independent report fields retain **MUST**.
- Tester independence and public-interface testing retain **SHOULD NOT** and **SHOULD**.
- Certification evidence and governance introduction remain **MAY**.
- The “where practical” continuous-validation qualification is preserved.

## Non-normative verification

- No illustrative value or implementation detail is promoted.
- Listed evidence and suite components retain the source's non-exhaustive strength.

## Editorial verification

- Independent verification remains distinct from Self-tested and Test-validated levels.
- Certification remains broader than protocol conformance.
- Certification marks cannot conceal tested profiles.
- Black-box testing remains compatible with proprietary and open-source implementations without requiring internal access.
