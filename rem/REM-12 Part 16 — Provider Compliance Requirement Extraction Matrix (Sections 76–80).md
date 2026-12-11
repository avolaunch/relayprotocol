# REM-12 Part 16 — Provider Compliance Requirement Extraction Matrix (Sections 76–80)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 76–80 of `design-notes/12-provider-compliance-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-12 sequence from `REM-12-169`.

---

## Extraction scope

This part covers Provider service-exit planning, retirement notice, disappearance resilience, Provider policy rights and transparent rejection classification.

Requirement identifiers continue at `REM-12-170`.

---

## REM-12-170 — Published Provider service-exit plan

**Source**  
Section 76 states that a compliant Provider must publish a service-exit plan.

**Requirement**  
A compliant Provider **MUST** publish a service-exit plan.

**Classification**  
Operational compliance; Provider shutdown; service-exit plan; publication.

---

## REM-12-171 — Service-exit plan coverage

**Source**  
Section 76 lists matters the service-exit plan should cover.

**Requirement**  
A Provider service-exit plan **SHOULD** cover:

1. user notice;
2. exports;
3. migrations;
4. API availability;
5. billing closure;
6. recovery copies;
7. transitional resolution;
8. residual deletion; and
9. support channels.

**Classification**  
Operational compliance; service-exit plan; recommended coverage.

---

## REM-12-172 — Reasonable service-retirement notice

**Source**  
Section 77 states that a Provider should give reasonable notice before discontinuing a service, subject to listed impossibility conditions.

**Requirement**  
A Provider **SHOULD** give reasonable notice before discontinuing a service, except where notice is impossible because of:

1. insolvency;
2. an emergency;
3. a legal order; or
4. a severe security Event.

**Classification**  
Operational compliance; service retirement; notice; qualified recommendation.

---

## REM-12-173 — Migration-access priority during retirement notice

**Source**  
Section 77 states that the Provider should prioritise migration access during the notice period.

**Requirement**  
A Provider **SHOULD** prioritise migration access during a service-retirement notice period.

**Classification**  
Operational compliance; service retirement; migration access; recommendation.

---

## REM-12-174 — Provider-disappearance resilience

**Source**  
Section 78 states that a Full Relay Provider should support at least one mechanism reducing catastrophic dependence on its continued existence.

**Requirement**  
A Full Relay Provider **SHOULD** support at least one mechanism that reduces catastrophic dependence on the Provider’s continued existence.

**Classification**  
Operational compliance; Full Relay Provider; disappearance resilience; recommendation.

---

## REM-12-175 — Provider policy definition and enforcement

**Source**  
Section 79 lists policy categories a Provider may define and enforce.

**Requirement**  
A Provider **MAY** define and enforce:

1. acceptable-use rules;
2. content restrictions;
3. storage limits;
4. rate limits;
5. legal requirements;
6. payment terms; and
7. regional availability.

**Classification**  
Policy compliance; Provider policy; definition; enforcement permission.

---

## REM-12-176 — No universal hosting obligation

**Source**  
Section 79 states that Relay compliance does not require every Provider to host every user or Record.

**Requirement**  
Relay compliance **MUST NOT** be interpreted as requiring every Provider to host every user or Record.

**Classification**  
Policy compliance; hosting scope; compliance interpretation; limitation.

---

## REM-12-177 — Rejection-reason distinction

**Source**  
Section 80 lists operation outcomes the Provider must distinguish.

**Requirement**  
A Provider **MUST** distinguish between:

1. a protocol-invalid operation;
2. Permission failure;
3. security rejection;
4. Provider policy rejection;
5. legal restriction; and
6. service-limit rejection.

**Classification**  
Policy compliance; rejection reason; outcome distinction.

---

## REM-12-178 — No generic protocol error for distinct rejections

**Source**  
Section 80 states that distinct rejection categories should not all appear as a generic protocol error.

**Requirement**  
Distinct rejection categories **SHOULD NOT** all appear as a generic protocol error.

**Classification**  
Policy compliance; rejection reason; generic error; recommendation.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 76–80; Section 81 and later suspension-accuracy requirements are excluded.
- No shutdown interval, notice duration, disappearance-resilience mechanism, policy content, error code or rejection format is selected.
- Service-exit coverage, retirement notice, migration priority, disappearance resilience and generic-error separation retain source-level **SHOULD** strength.
- Retirement-notice exceptions remain limited to the source-listed impossibility conditions.

## Numbering verification

- Previous endpoint: `REM-12-169`.
- Current range: `REM-12-170` through `REM-12-178`.
- Nine identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All exit-plan, retirement, resilience, policy-right and rejection-transparency controls remain represented.
- Provider policy permission remains separate from the limitation on interpreting Relay compliance as universal hosting.

## Normative-language verification

- Compliant Providers publish service-exit plans.
- Retirement notice remains reasonable and subject only to source-listed impossibility conditions.
- Migration access receives priority during the notice period at recommendation strength.
- Providers retain source-defined policy rights without acquiring a universal hosting obligation.
- Operational, Permission, security, policy, legal and service-limit rejections remain distinguishable.

## Non-normative verification

- User-held recovery exports, independent backup service, mirrored Identity Documents, external recovery authority and replicated signed state remain non-normative examples of disappearance-resilience mechanisms.
- No illustrative shutdown, policy or error-handling workflow has been introduced.

## Editorial verification

- Provider, Relay, API, Event, Record, Permission and Identity Document terminology follows established capitalisation.
- “Reasonable,” “impossible,” “at least one,” and source-level recommendation strengths remain intact.
- No unsupported notice period, mandatory resilience mechanism or universal hosting entitlement has been added.
