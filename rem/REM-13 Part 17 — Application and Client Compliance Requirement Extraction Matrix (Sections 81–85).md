# REM-13 Part 17 — Application and Client Compliance Requirement Extraction Matrix (Sections 81–85)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 81–85 of `design-notes/13-application-and-client-compliance-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-13 sequence from `REM-13-198`.

---

## Extraction scope

This part covers installation isolation, local-storage security, Application incident response, compromised-Application response and purpose limitation.

Requirement identifiers continue at `REM-13-199`.

---

## REM-13-199 — Installation-compromise isolation

**Source**  
Section 81 recommends that compromise of one installation not automatically compromise listed wider authorities and installations.

**Requirement**  
Compromise of one Application installation **SHOULD NOT** automatically compromise:

1. every installation;
2. root identity authority;
3. recovery authority; or
4. migration authority.

**Classification**  
Installation isolation; compromise; root authority; recovery; migration; recommendation.

---

## REM-13-200 — Independent installation revocation where supported

**Source**  
Section 81 recommends independent revocation for each installation where supported.

**Requirement**  
Where supported, each Application installation **SHOULD** have independent revocation.

**Classification**  
Installation isolation; revocation; support qualification; recommendation.

---

## REM-13-201 — Local restricted and private Record protection

**Source**  
Section 82 recommends suitable device security for locally stored restricted or private Records and lists possible controls.

**Requirement**  
Applications storing restricted or private Records locally **SHOULD** use suitable device security, such as:

1. platform-secured storage;
2. encryption;
3. authenticated sessions;
4. secure deletion where practical; and
5. inactivity locking.

**Classification**  
Local storage; restricted Record; private Record; device security; encryption; secure deletion.

---

## REM-13-202 — Published Application security contact

**Source**  
Section 83 requires the Application Controller to publish a security contact.

**Requirement**  
The Application Controller **MUST** publish a security contact.

**Classification**  
Application incident response; Application Controller; security contact; publication.

---

## REM-13-203 — Application incident-response process

**Source**  
Section 83 lists incident categories for which the Application Controller must have a process.

**Requirement**  
The Application Controller **MUST** have a process for:

1. key compromise;
2. token compromise;
3. malicious release;
4. data leak;
5. unauthorised retention; and
6. sub-processor compromise.

**Classification**  
Application incident response; key; token; release; data leak; retention; sub-processor.

---

## REM-13-204 — Material incident notification

**Source**  
Section 83 recommends informing affected users and Providers where materially necessary.

**Requirement**  
Affected users and Providers **SHOULD** be informed of an Application incident where materially necessary.

**Classification**  
Application incident response; user notification; Provider notification; materiality qualification.

---

## REM-13-205 — Compromised-Application response

**Source**  
Section 84 lists actions an Application should take when compromised.

**Requirement**  
If an Application is compromised, it **SHOULD**:

1. revoke affected keys;
2. publish an updated Application Manifest;
3. notify Providers;
4. stop unsafe processing;
5. support user review;
6. identify affected installations or Permission Grants; and
7. require re-authorisation where needed.

**Classification**  
Compromised Application; key revocation; Manifest; Provider notification; user review; installation; Permission Grant; re-authorisation.

---

## REM-13-206 — No automatic invalidation of valid canonical Records after compromise

**Source**  
Section 84 prohibits Application compromise from automatically invalidating canonical Records previously created through valid authority.

**Requirement**  
Application compromise **MUST NOT** automatically invalidate canonical Records previously created through valid authority.

**Classification**  
Compromised Application; canonical Record; valid authority; invalidation; prohibition.

---

## REM-13-207 — Approved and lawful purpose limitation

**Source**  
Section 85 requires Applications to use Relay data only for approved and lawful purposes.

**Requirement**  
Applications **MUST** use Relay data only for approved and lawful purposes.

**Classification**  
Purpose limitation; Relay data; approval; lawfulness.

---

## REM-13-208 — Record possession does not imply unrelated-use Permission

**Source**  
Section 85 lists purposes not implied merely by possession of a Record.

**Requirement**  
Possession of a Record **MUST NOT** imply Permission to use it for:

1. advertising;
2. profiling;
3. resale;
4. general training;
5. unrelated analytics; or
6. identity inference.

**Classification**  
Purpose limitation; Record possession; advertising; profiling; resale; training; analytics; identity inference; prohibition.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 81–85; Section 86 and later data-minimisation requirements are excluded.
- Device-security controls remain illustrative rather than exhaustive.
- No revocation architecture, encryption method, incident-reporting timetable, materiality threshold or legal-purpose taxonomy is selected.

## Numbering verification

- Previous endpoint: `REM-13-198`.
- Current range: `REM-13-199` through `REM-13-208`.
- Ten identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All four compromise-isolation targets, five device-security examples, six incident categories, seven compromise responses and six unrelated purposes remain represented.
- Incident response and canonical-Record validity remain separate.

## Normative-language verification

- Installation isolation and independent revocation retain SHOULD strength.
- Device protection retains SHOULD strength and “where practical” qualification.
- Security-contact publication and incident processes remain mandatory.
- Notification retains SHOULD strength and material-necessity qualification.
- Compromise response retains SHOULD strength.
- Records created through valid authority are not automatically invalidated.
- Relay data use remains both approved and lawful.

## Non-normative verification

- Device-security examples generate no exclusive mandatory security control set.

## Editorial verification

- Independent revocation remains conditional on support.
- Re-authorisation remains required only where needed within the recommended response.
- Possession does not become authority for advertising, profiling, resale, training, unrelated analytics or identity inference.
