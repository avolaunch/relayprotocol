# REM-13 Part 4 — Application and Client Compliance Requirement Extraction Matrix (Sections 16–20)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 16–20 of `design-notes/13-application-and-client-compliance-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-13 sequence from `REM-13-054`.

---

## Extraction scope

This part covers Permission-request minimisation and clarity, partial Permission Grants, prohibition of Application self-expansion and Application responsibility for limiting its own behaviour.

Requirement identifiers continue at `REM-13-055`.

---

## REM-13-055 — Permission request minimisation

**Source**  
Section 16 requires an Application to request only access reasonably required for its intended functionality.

**Requirement**  
An Application **MUST** request only the access reasonably required for the intended functionality.

**Classification**  
Permission Request; minimisation; intended functionality.

---

## REM-13-056 — No unnecessarily broad Repository access

**Source**  
Section 16 prohibits requesting entire-Repository access when narrower public profile and article access is sufficient.

**Requirement**  
An Application **MUST NOT** request entire-Repository access when narrower access is reasonably sufficient for its intended functionality.

**Classification**  
Permission Request; Repository access; scope minimisation; prohibition.

---

## REM-13-057 — No speculative deletion rights

**Source**  
Section 16 prohibits requesting deletion rights merely because deletion may be useful later.

**Requirement**  
An Application **MUST NOT** request deletion rights merely because deletion may be useful later.

**Classification**  
Permission Request; deletion authority; speculative access; prohibition.

---

## REM-13-058 — Concrete Permission consequences

**Source**  
Section 17 requires Permission Requests to describe concrete consequences.

**Requirement**  
Permission Requests **MUST** describe concrete consequences.

**Classification**  
Permission Request; clarity; consequences; mandatory disclosure.

---

## REM-13-059 — Recommended Permission Request explanations

**Source**  
Section 17 lists information a compliant Permission Request should explain.

**Requirement**  
A compliant Permission Request **SHOULD** explain:

1. which Record types are accessed;
2. whether the Application may create, edit or delete;
3. whether access continues in the background;
4. whether data is retained externally;
5. whether AI processing occurs;
6. whether third parties receive data; and
7. when the Permission expires.

**Classification**  
Permission Request; recommended disclosure; access; retention; AI; sharing; expiry.

---

## REM-13-060 — No reliance solely on vague Permission language

**Source**  
Section 17 prohibits relying solely on vague Permission phrases.

**Requirement**  
An Application **MUST NOT** rely solely on vague Permission language such as “Improve your experience,” “Access your account” or “Use your data.”

**Classification**  
Permission Request; vague language; concrete consequences; prohibition.

---

## REM-13-061 — Reduced-grant operation where technically possible

**Source**  
Section 18 recommends continued operation with a reduced Permission Grant where technically possible.

**Requirement**  
Where technically possible, an Application **SHOULD** continue operating with a reduced Permission Grant.

**Classification**  
Partial Permission; reduced grant; continued operation; technical qualification.

---

## REM-13-062 — Optional-feature disabling after denied access

**Source**  
Section 18 permits an Application to disable an affected feature when the user denies optional access.

**Requirement**  
If the user denies optional access, an Application **MAY** disable the affected feature.

**Classification**  
Optional access; feature availability; permission; user denial.

---

## REM-13-063 — No false essentiality claim for optional Permissions

**Source**  
Section 18 prohibits falsely describing optional Permissions as essential.

**Requirement**  
An Application **MUST NOT** falsely describe optional Permissions as essential.

**Classification**  
Optional Permission; essentiality claim; accuracy; prohibition.

---

## REM-13-064 — No Application self-expansion

**Source**  
Section 19 lists authority-expansion actions an Application must never perform.

**Requirement**  
An Application **MUST NOT**:

1. expand its own Permission Grant;
2. mint new capabilities beyond the Grant;
3. use one installation to authorise another without permission;
4. convert Record access into identity-management authority; or
5. infer access to related Records from one granted Record.

**Classification**  
Permission Grant; authority expansion; installation; capability; prohibition.

---

## REM-13-065 — Valid approval for expanded authority

**Source**  
Section 19 requires valid approval for all expanded authority.

**Requirement**  
All expanded Application authority **MUST** require valid approval.

**Classification**  
Expanded authority; approval; mandatory condition.

---

## REM-13-066 — Application self-limitation responsibility

**Source**  
Section 20 states that Provider enforcement of canonical access does not remove the Application's responsibility to limit its own behaviour.

**Requirement**  
An Application **MUST** limit its own behaviour to authorised activity even when the Provider enforces canonical access.

**Classification**  
Permission enforcement; Application responsibility; Provider boundary; self-limitation.

---

## REM-13-067 — Prohibited unauthorised-access attempts

**Source**  
Section 20 lists access behaviour a compliant Application must not attempt.

**Requirement**  
A compliant Application **MUST NOT** attempt to:

1. probe unauthorised Records;
2. reuse expired tokens;
3. retain access after revocation;
4. bypass collection restrictions;
5. use public endpoints to reconstruct restricted information; or
6. continue private Event subscriptions after Permission ends.

**Classification**  
Permission enforcement; unauthorised access; token expiry; revocation; restricted information; Event subscription; prohibition.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 16–20; Section 21 and later revocation-response requirements are excluded.
- Illustrative Permission phrases remain examples of vague language and do not define a fixed user-interface vocabulary.
- No Permission syntax, scope registry, approval mechanism, token format or feature design is selected.

## Numbering verification

- Previous endpoint: `REM-13-054`.
- Current range: `REM-13-055` through `REM-13-067`.
- Thirteen identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All seven recommended Permission disclosures, five prohibited self-expansion actions and six prohibited unauthorised-access attempts remain represented.
- Provider enforcement and Application self-limitation remain distinct responsibilities.

## Normative-language verification

- Requested access remains limited by reasonable necessity and intended functionality.
- Permission Request explanations retain SHOULD strength.
- Reduced-grant operation retains SHOULD strength and the “where technically possible” qualification.
- Feature disabling remains permitted only for the feature affected by denied optional access.
- Expanded authority always requires valid approval.

## Non-normative verification

- Example broad and narrow scopes and vague phrases generate no selected Permission wording or scope identifier.

## Editorial verification

- Optional access remains distinct from essential access.
- Deletion authority remains unavailable on speculative future usefulness alone.
- Record access does not become identity-management authority.
- Public endpoints cannot be used to reconstruct restricted information.
