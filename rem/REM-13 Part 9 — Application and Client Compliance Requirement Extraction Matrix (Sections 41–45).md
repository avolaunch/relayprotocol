# REM-13 Part 9 — Application and Client Compliance Requirement Extraction Matrix (Sections 41–45)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 41–45 of `design-notes/13-application-and-client-compliance-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-13 sequence from `REM-13-114`.

---

## Extraction scope

This part covers non-canonical local Application state, the user-expected continuity test, derived data, derived-data provenance and canonicalisation of derived output.

Requirement identifiers continue at `REM-13-115`.

---

## REM-13-115 — Non-canonical local Application state

**Source**  
Section 41 permits Applications to keep local state that is not canonical.

**Requirement**  
Applications **MAY** keep local state that is not canonical.

**Classification**  
Local Application state; canonicality; permission.

---

## REM-13-116 — Local-state examples are non-normative

**Source**  
Section 41 lists examples of local Application state.

**Requirement**  
**Non-normative Examples:** local Application state may include an open tab, window size, scroll position, dismissed tooltip, temporary filter, render cache or unsaved form input.

**Classification**  
Non-normative; local state; interface state; temporary state.

---

## REM-13-117 — Local-state portability qualification

**Source**  
Section 41 states that local state need not be portable unless represented as persistent user-owned state.

**Requirement**  
Local Application state **MUST NOT** be required to be portable unless the Application represents it as persistent user-owned state.

**Classification**  
Local state; portability; persistent user-owned state; limitation and exception.

---

## REM-13-118 — Portable storage under reasonable continuity expectation

**Source**  
Section 42 recommends considering portable storage when a reasonable user expects state to survive Application replacement.

**Requirement**  
An Application **SHOULD** consider storing state portably when a reasonable user would expect that state to survive replacement of the Application.

**Classification**  
User-expected continuity; portable storage; Application replacement; recommendation.

---

## REM-13-119 — Continuity-state examples are non-normative

**Source**  
Section 42 lists examples of state a user may expect to survive replacement.

**Requirement**  
**Non-normative Examples:** continuity-relevant state may include a saved draft, project structure, reading list, notification preferences, custom content organisation, automation rules or long-term annotations.

**Classification**  
Non-normative; continuity expectation; portable state; illustrative feature data.

---

## REM-13-120 — Substantive-work and digital-life continuity test

**Source**  
Section 42 states the test for whether loss of state would indicate Application lock-in.

**Requirement**  
When assessing portable storage, an Application **SHOULD** consider whether loss of the state would leave the user's substantive work or ongoing digital life trapped in the Application.

**Classification**  
User-expected continuity; substantive work; digital life; lock-in test.

---

## REM-13-121 — Derived-data creation

**Source**  
Section 43 lists data an Application may derive.

**Requirement**  
An Application **MAY** derive:

1. recommendation scores;
2. feed rankings;
3. summaries;
4. inferred topics;
5. analytics;
6. search indexes;
7. engagement estimates; and
8. reputation projections.

**Classification**  
Derived data; recommendation; ranking; inference; analytics; index; reputation; permission.

---

## REM-13-122 — Derived data is not automatically canonical

**Source**  
Section 43 states that derived data is not automatically canonical.

**Requirement**  
Derived data **MUST NOT** be treated as automatically canonical.

**Classification**  
Derived data; canonicality; prohibition.

---

## REM-13-123 — Recommended derived-data provenance

**Source**  
Section 44 lists provenance information an Application should identify where derived data is displayed or saved.

**Requirement**  
Where derived data is displayed or saved, an Application **SHOULD** identify:

1. producer;
2. source Records;
3. derivation time;
4. methodology category;
5. whether the result is current; and
6. whether the result entered the canonical Repository.

**Classification**  
Derived data; provenance; source Record; methodology; currency; canonical Repository.

---

## REM-13-124 — Conditions for canonical derived output

**Source**  
Section 45 lists the conditions under which a derived output becomes canonical.

**Requirement**  
A derived output **MUST** become canonical only when:

1. the Controller approves or authorises it;
2. the Repository accepts it;
3. provenance is retained; and
4. its Schema permits canonical storage.

**Classification**  
Derived output; canonicalisation; Controller authority; Repository acceptance; provenance; Schema.

---

## REM-13-125 — No unauthorised inferred Records

**Source**  
Section 45 prohibits filling the user's Repository with inferred Records without authority.

**Requirement**  
An Application **MUST NOT** fill the user's Repository with inferred Records without authority.

**Classification**  
Derived output; inferred Record; Repository; authority; prohibition.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 41–45; Section 46 and later hidden-profile requirements are excluded.
- Local-state and continuity-state examples remain non-normative.
- No local-state format, portable Schema, derivation method, methodology taxonomy or approval mechanism is selected.

## Numbering verification

- Previous endpoint: `REM-13-114`.
- Current range: `REM-13-115` through `REM-13-125`.
- Eleven identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All seven local-state examples, seven continuity examples, eight derived-data categories, six provenance fields and four canonicalisation conditions remain represented.
- Derived-data creation remains separate from derived-output canonicalisation.

## Normative-language verification

- Local non-canonical state and derived-data creation remain permitted.
- Local-state portability retains the persistent-user-owned-state exception.
- User-expected portability and the continuity test retain SHOULD strength.
- Derived data does not become canonical automatically.
- Canonicalisation requires all four source conditions.
- Inferred Records require authority.

## Non-normative verification

- Local-state and expected-continuity examples generate no mandatory portable feature set.

## Editorial verification

- “Reasonable user” and Application-replacement qualifications remain explicit.
- Provenance recommendations apply when derived data is displayed or saved.
- Controller approval, Repository acceptance, provenance and Schema permission remain cumulative canonicalisation conditions.
