# REM-12 Part 14 — Provider Compliance Requirement Extraction Matrix (Sections 66–70)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 66–70 of `design-notes/12-provider-compliance-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-12 sequence from `REM-12-151`.

---

## Extraction scope

This part covers data minimisation, Provider-surveillance limits, private-Record confidentiality, access logging, retention disclosure and residual-data handling.

Requirement identifiers continue at `REM-12-152`.

---

## REM-12-152 — Provider data minimisation

**Source**  
Section 66 lists purposes for which the Provider should collect only necessary information.

**Requirement**  
A Provider **SHOULD** collect only information necessary for:

1. operating the service;
2. security;
3. billing;
4. legal compliance; and
5. explicitly approved optional features.

**Classification**  
Privacy compliance; data minimisation; purpose limitation; recommendation.

---

## REM-12-153 — No unlimited Provider surveillance entitlement

**Source**  
Section 66 states that Relay compliance does not permit unlimited Provider surveillance.

**Requirement**  
A Provider **MUST NOT** treat Relay compliance as permission for unlimited Provider surveillance.

**Classification**  
Privacy compliance; Provider surveillance; permission limitation.

---

## REM-12-154 — Restricted and private Record confidentiality

**Source**  
Section 67 lists parties and contexts to which restricted and private Records must not be exposed.

**Requirement**  
Restricted and private Records **MUST NOT** be exposed to:

1. unauthorised Applications;
2. public Indexers;
3. unrelated Provider roles;
4. other customers; or
5. logs without appropriate controls.

**Classification**  
Privacy compliance; restricted Record; private Record; confidentiality.

---

## REM-12-155 — Practical sensitive-access logging

**Source**  
Section 68 states that sensitive-data access by Provider personnel or privileged systems should be logged where practical.

**Requirement**  
Sensitive-data access by Provider personnel or privileged systems **SHOULD** be logged where practical.

**Classification**  
Privacy compliance; sensitive data; privileged access; qualified recommendation.

---

## REM-12-156 — Access-log category distinction

**Source**  
Section 68 lists access categories the Provider should distinguish.

**Requirement**  
A Provider **SHOULD** distinguish:

1. ordinary automated storage access;
2. Application access;
3. administrative access;
4. emergency access; and
5. legal access.

**Classification**  
Privacy compliance; access logging; access category; recommendation.

---

## REM-12-157 — Retention disclosure

**Source**  
Section 69 lists data and account contexts for which the Provider must disclose retention.

**Requirement**  
A Provider **MUST** disclose retention for:

1. active Repository data;
2. deleted Records;
3. Blobs;
4. backups;
5. Events;
6. audit logs;
7. migration copies;
8. suspended accounts; and
9. closed accounts.

**Classification**  
Privacy compliance; retention; disclosure.

---

## REM-12-158 — Operational and legal retention distinction

**Source**  
Section 69 states that the Provider must distinguish operational retention from legal retention.

**Requirement**  
A Provider **MUST** distinguish operational retention from legal retention.

**Classification**  
Privacy compliance; operational retention; legal retention; distinction.

---

## REM-12-159 — Residual-data disclosure

**Source**  
Section 70 lists residual-data information the Provider must disclose after migration or account closure.

**Requirement**  
After migration or account closure, a Provider **MUST** disclose:

1. what data remains;
2. why it remains;
3. where it remains;
4. whether it remains accessible;
5. the planned deletion time; and
6. legal exceptions.

**Classification**  
Privacy compliance; residual data; migration; account closure; disclosure.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 66–70; Section 71 and later optional-processing requirements are excluded.
- No data category, collection mechanism, logging technology, retention period, deletion schedule or legal exception is selected.
- Data minimisation and access logging retain source-level **SHOULD** strength.
- Sensitive-access logging remains qualified by practicality, and log exposure remains qualified by appropriate controls.

## Numbering verification

- Previous endpoint: `REM-12-151`.
- Current range: `REM-12-152` through `REM-12-159`.
- Eight identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All minimisation, surveillance, confidentiality, logging, retention and residual-data controls remain represented.
- Retention disclosure remains separate from the mandatory operational-versus-legal distinction.

## Normative-language verification

- Data collection remains limited to necessary, source-listed purposes at recommendation strength.
- Relay compliance creates no unlimited surveillance permission.
- Restricted and private Records remain protected across every source-listed exposure context.
- Retention and residual-data practices remain transparently disclosed.
- Operational retention remains distinguishable from legal retention.

## Non-normative verification

- No illustrative data-collection, access-log or retention workflow has been introduced.
- Source-listed purposes, access categories and retention contexts remain source-derived lists rather than editorial implementation examples.

## Editorial verification

- Relay, Provider, Record, Application, Indexer, Repository, Blob and Event terminology follows established capitalisation.
- “Necessary,” “explicitly approved,” “where practical,” “appropriate controls” and legal qualifications remain intact.
- No unsupported retention period, deletion deadline or surveillance exception has been added.
