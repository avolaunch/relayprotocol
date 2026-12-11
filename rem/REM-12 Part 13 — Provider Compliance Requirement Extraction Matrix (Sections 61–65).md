# REM-12 Part 13 — Provider Compliance Requirement Extraction Matrix (Sections 61–65)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 61–65 of `design-notes/12-provider-compliance-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-12 sequence from `REM-12-141`.

---

## Extraction scope

This part covers security incident reporting, role-separated compromise containment, recovery safeguards, abuse prevention and role-based processing.

Requirement identifiers continue at `REM-12-142`.

---

## REM-12-142 — Published security contact and incident process

**Source**  
Section 61 states that a compliant Provider must publish a security contact and incident process.

**Requirement**  
A compliant Provider **MUST** publish a security contact and incident process.

**Classification**  
Security compliance; security contact; incident process; publication.

---

## REM-12-143 — Material-incident disclosure

**Source**  
Section 61 lists information the Provider should disclose where a material incident affects Relay users.

**Requirement**  
Where a material incident affects Relay users, a Provider **SHOULD** disclose:

1. affected services;
2. the affected time period;
3. affected authority;
4. likely impact;
5. required user action;
6. key rotation or revocation; and
7. migration implications.

**Classification**  
Security compliance; material incident; user disclosure; recommendation.

---

## REM-12-144 — Role-separated compromise containment

**Source**  
Section 62 states that compromise of one role should not automatically compromise every role.

**Requirement**  
Compromise of one Provider or ecosystem role **SHOULD NOT** automatically compromise every role.

**Classification**  
Security compliance; role separation; compromise containment; recommendation.

---

## REM-12-145 — Stronger identity-authority recovery controls

**Source**  
Section 63 states that Provider-assisted recovery must use stronger controls than ordinary password reset where it can affect Identity authority.

**Requirement**  
Provider-assisted recovery **MUST** use stronger controls than ordinary password reset where recovery can affect Identity authority.

**Classification**  
Security compliance; assisted recovery; Identity authority; qualified requirement.

---

## REM-12-146 — Recovery safeguard support

**Source**  
Section 63 lists safeguards Provider-assisted recovery should support.

**Requirement**  
Provider-assisted recovery **SHOULD** support:

1. delay;
2. device notification;
3. secondary approval;
4. an audit Event;
5. key replacement; and
6. emergency revocation.

**Classification**  
Security compliance; recovery safeguard; recommendation.

---

## REM-12-147 — Permitted reasonable abuse controls

**Source**  
Section 64 lists abuse categories against which the Provider may apply reasonable controls.

**Requirement**  
A Provider **MAY** apply reasonable controls against:

1. spam;
2. malware;
3. denial of service;
4. automated scraping abuse;
5. fraudulent Identities;
6. illegal content; and
7. excessive resource use.

**Classification**  
Security compliance; abuse prevention; reasonable control; permission.

---

## REM-12-148 — No identity-ownership disguise for abuse controls

**Source**  
Section 64 states that abuse controls must not be disguised as Identity ownership.

**Requirement**  
A Provider’s abuse controls **MUST NOT** be disguised as Provider ownership of an Identity.

**Classification**  
Security compliance; abuse control; Identity ownership; prohibition.

---

## REM-12-149 — Suspension portability for unaffected lawful data

**Source**  
Section 64 states that, where lawful and possible, suspension should preserve export or migration capability for unaffected lawful data.

**Requirement**  
Where lawful and possible, a Provider suspension **SHOULD** preserve export or migration capability for unaffected lawful data.

**Classification**  
Security compliance; suspension; lawful data; portability; qualified recommendation.

---

## REM-12-150 — Multi-role processing separation

**Source**  
Section 65 lists roles for which a multi-role Provider must separate processing.

**Requirement**  
A multi-role Provider **MUST** separate processing performed as:

1. host;
2. Application;
3. Indexer;
4. AI Service;
5. Backup Provider; and
6. analytics provider.

**Classification**  
Privacy compliance; multi-role Provider; processing separation.

---

## REM-12-151 — No silent secondary-use authority from hosting access

**Source**  
Section 65 states that hosting access must not silently authorise optional secondary uses.

**Requirement**  
Hosting access **MUST NOT** silently authorise optional secondary uses.

**Classification**  
Privacy compliance; hosting access; secondary use; authorisation prohibition.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 61–65; Section 66 and later data-minimisation requirements are excluded.
- No incident-notification deadline, recovery method, abuse-detection mechanism, suspension process or organisational separation architecture is selected.
- Incident disclosure, compromise containment, recovery safeguards and suspension portability retain source-level **SHOULD** strength.
- Compromise examples remain non-normative and suspension portability remains qualified by lawfulness and possibility.

## Numbering verification

- Previous endpoint: `REM-12-141`.
- Current range: `REM-12-142` through `REM-12-151`.
- Ten identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All incident, containment, recovery, abuse-prevention, suspension and role-processing controls remain represented.
- Reasonable abuse-control permission remains separate from Identity-ownership and portability constraints.

## Normative-language verification

- Compliant Providers publish both a security contact and incident process.
- Identity-authority recovery uses stronger controls than ordinary password reset.
- Abuse controls remain reasonable and cannot imply Provider ownership of Identity.
- Suspension preserves portability only where lawful and possible and only for unaffected lawful data.
- Multi-role processing remains separated and hosting access does not silently authorise optional uses.

## Non-normative verification

- First-party Application, Blob Service, Resolver and support-system compromise scenarios remain non-normative examples of containment.
- No illustrative incident, recovery or suspension workflow has been introduced.

## Editorial verification

- Relay, Provider, Identity, Event, Application, Indexer, AI Service, Backup Provider and Blob Service terminology follows established capitalisation.
- “Material,” “where it can affect,” “reasonable,” “where lawful and possible,” and “unaffected lawful data” qualifications remain intact.
- No unsupported recovery factor, incident deadline or suspension exception has been added.
