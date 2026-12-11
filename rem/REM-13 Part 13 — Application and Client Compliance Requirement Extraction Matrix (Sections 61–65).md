# REM-13 Part 13 — Application and Client Compliance Requirement Extraction Matrix (Sections 61–65)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 61–65 of `design-notes/13-application-and-client-compliance-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-13 sequence from `REM-13-162`.

---

## Extraction scope

This part covers visibility changes, external retention declarations, distinct AI-purpose disclosure, external model-provider disclosure and AI context minimisation.

Requirement identifiers continue at `REM-13-163`.

---

## REM-13-163 — Future access and distribution after visibility restriction

**Source**  
Section 61 requires future access and distribution to be updated when a Record changes from public to restricted or private.

**Requirement**  
If a Record changes from public to restricted or private, an Application **MUST** update future access and distribution.

**Classification**  
Record visibility; restricted Record; private Record; access; distribution.

---

## REM-13-164 — No indefinite public-display authority from prior cache

**Source**  
Section 61 states that a previously public cache does not grant indefinite authority to keep displaying the Record as public.

**Requirement**  
A previously public cache **MUST NOT** grant indefinite authority to continue displaying a restricted or private Record as public under Relay compliance.

**Classification**  
Record visibility; public cache; display authority; restriction; prohibition.

---

## REM-13-165 — Separate legal and archival exceptions

**Source**  
Section 61 states that legal and archival exceptions may apply separately.

**Requirement**  
Legal and archival exceptions **MAY** apply separately to visibility-change handling.

**Classification**  
Record visibility; legal exception; archival exception; permission.

---

## REM-13-166 — External Relay-data retention declaration

**Source**  
Section 62 requires the Application to declare whether it retains Relay data outside the source Repository.

**Requirement**  
An Application **MUST** declare whether it retains Relay data outside the source Repository.

**Classification**  
External retention; Relay data; source Repository; disclosure.

---

## REM-13-167 — Retention declarations are non-normative options

**Source**  
Section 62 lists possible external-retention declarations.

**Requirement**  
**Non-normative Design Options:** an external-retention declaration may describe no retention, session-only retention, temporary cache, offline device copy, retention until revocation, retention for a specified period or indefinite retention.

**Classification**  
Non-normative; external retention; declaration vocabulary; illustrative options.

---

## REM-13-168 — Retention declaration accuracy

**Source**  
Section 62 requires the external-retention declaration to match actual behaviour.

**Requirement**  
An Application's external-retention declaration **MUST** match its actual behaviour.

**Classification**  
External retention; declaration accuracy; actual behaviour.

---

## REM-13-169 — AI-purpose disclosure

**Source**  
Section 63 lists AI activities an Application invoking AI must disclose.

**Requirement**  
An Application invoking AI **MUST** disclose whether it performs:

1. inference;
2. summarisation;
3. generation;
4. personalisation;
5. embedding;
6. retrieval;
7. fine-tuning;
8. evaluation;
9. general model training; or
10. human review.

**Classification**  
AI Client; purpose disclosure; inference; generation; embedding; training; evaluation; human review.

---

## REM-13-170 — No combined permission for all AI uses

**Source**  
Section 63 prohibits combining all AI uses under one Permission.

**Requirement**  
An Application **MUST NOT** combine all AI uses under one Permission.

**Classification**  
AI Client; purpose separation; Permission; prohibition.

---

## REM-13-171 — External model-provider disclosure

**Source**  
Section 64 lists information an Application should identify where an external model provider receives Relay data.

**Requirement**  
Where an external model provider receives Relay data, an Application **SHOULD** identify:

1. the provider;
2. data categories sent;
3. processing purpose;
4. retention;
5. training policy;
6. region where relevant; and
7. whether humans may review data.

**Classification**  
External model provider; Relay data; purpose; retention; training; region; human review.

---

## REM-13-172 — AI context minimisation

**Source**  
Section 65 requires an AI Client to send only Records reasonably necessary for the requested task.

**Requirement**  
An AI Client **MUST** send only the Records reasonably necessary for the requested task.

**Classification**  
AI Client; context minimisation; Record; reasonable necessity; requested task.

---

## REM-13-173 — No whole-Repository transmission when a limited set suffices

**Source**  
Section 65 recommends against transmitting the entire Repository when a limited Record set is sufficient.

**Requirement**  
An AI Client **SHOULD NOT** transmit the entire Repository when a limited Record set is sufficient.

**Classification**  
AI Client; Repository; limited Record set; minimisation; recommendation.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 61–65; Section 66 and later AI-output requirements are excluded.
- Possible retention declarations remain non-normative design options.
- No visibility-control mechanism, legal rule, retention vocabulary, AI Permission syntax or model-provider registry is selected.

## Numbering verification

- Previous endpoint: `REM-13-162`.
- Current range: `REM-13-163` through `REM-13-173`.
- Eleven identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All seven illustrative retention declarations, ten AI activities and seven model-provider disclosure fields remain represented.
- Visibility, retention and AI-purpose duties remain separate.

## Normative-language verification

- Future access and distribution follow changed visibility.
- Prior public caching does not grant indefinite public-display authority.
- Legal and archival exceptions remain separately permitted.
- Retention disclosure and accuracy remain mandatory.
- AI uses cannot be collapsed into one Permission.
- External-provider disclosure retains SHOULD strength and regional relevance qualification.
- Context remains limited by reasonable task necessity.

## Non-normative verification

- Retention labels generate no mandatory standard vocabulary or permitted retention outcome.

## Editorial verification

- Visibility requirements govern future access and distribution.
- “Where relevant” remains attached to region disclosure.
- Whole-Repository transmission retains SHOULD NOT strength and the limited-set-sufficiency condition.
