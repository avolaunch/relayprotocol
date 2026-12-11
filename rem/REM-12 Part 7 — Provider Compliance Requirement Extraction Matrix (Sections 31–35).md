# REM-12 Part 7 — Provider Compliance Requirement Extraction Matrix (Sections 31–35)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 31–35 of `design-notes/12-provider-compliance-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-12 sequence from `REM-12-081`.

---

## Extraction scope

This part covers operational migration, source-Provider and destination-Provider duties, migration charges and lock-in prohibitions, and reasoned migration refusal.

Requirement identifiers continue at `REM-12-082`.

---

## REM-12-082 — Operational migration support

**Source**  
Section 31 states that a compliant Provider must support operational migration, not merely export, and lists its constituent operations.

**Requirement**  
A compliant Provider **MUST** support operational migration, not merely export, including:

1. destination authorisation;
2. Repository transfer;
3. Blob transfer or verified reference transfer;
4. integrity verification;
5. incremental synchronisation;
6. cutover;
7. Identity Document update;
8. source-write deactivation; and
9. transitional redirection, where supported.

**Classification**  
Migration compliance; operational migration; required support.

---

## REM-12-083 — Source Provider migration duties

**Source**  
Section 32 lists the Provider’s mandatory duties when acting as a migration source.

**Requirement**  
A Provider acting as a migration source **MUST**:

1. verify migration authority;
2. produce the required export;
3. expose the Migration Snapshot Head;
4. transfer or expose required data;
5. preserve changes created during transfer;
6. provide final synchronisation;
7. participate in final-head agreement;
8. stop accepting canonical writes after cutover; and
9. disclose residual-data retention.

**Classification**  
Migration compliance; source Provider; migration duties.

---

## REM-12-084 — Destination Provider migration duties

**Source**  
Section 33 lists the Provider’s mandatory duties when acting as a migration destination.

**Requirement**  
A Provider acting as a migration destination **MUST**:

1. verify migration authority;
2. declare capabilities;
3. disclose unsupported features;
4. preserve unknown Schemas;
5. verify imported history;
6. verify Blobs;
7. confirm the final Repository Head;
8. avoid serving incomplete state as complete;
9. issue new operational credentials; and
10. activate only after valid cutover.

**Classification**  
Migration compliance; destination Provider; migration duties.

---

## REM-12-085 — No technical migration lock-in

**Source**  
Section 34 states that a Provider must not make migration technically impossible as a retention mechanism.

**Requirement**  
A Provider **MUST NOT** make migration technically impossible as a retention mechanism.

**Classification**  
Migration compliance; technical lock-in; prohibition.

---

## REM-12-086 — Permitted reasonable migration charges

**Source**  
Section 34 lists circumstances for which reasonable migration charges may be permitted.

**Requirement**  
Reasonable migration charges **MAY** be permitted for:

1. very large data transfer;
2. physical media;
3. exceptional support; and
4. lawful outstanding obligations.

**Classification**  
Migration compliance; reasonable charges; permission.

---

## REM-12-087 — Migration-charge disclosure

**Source**  
Section 34 states that migration charges must be disclosed.

**Requirement**  
A Provider **MUST** disclose migration charges.

**Classification**  
Migration compliance; charges; disclosure.

---

## REM-12-088 — No artificial migration lock-in penalty

**Source**  
Section 34 states that migration charges must not function as an artificial lock-in penalty.

**Requirement**  
Migration charges **MUST NOT** function as an artificial lock-in penalty.

**Classification**  
Migration compliance; charges; lock-in penalty; prohibition.

---

## REM-12-089 — Reasoned migration refusal

**Source**  
Section 35 states that, where a Provider cannot perform all or part of a migration, it must identify the reason.

**Requirement**  
Where a Provider cannot perform all or part of a migration, it **MUST** identify the reason.

**Classification**  
Migration compliance; refusal; reason disclosure.

---

## REM-12-090 — No avoidably generic migration refusal

**Source**  
Section 35 states that a generic refusal is insufficient where a more precise explanation can safely be provided.

**Requirement**  
A Provider **MUST NOT** give only a generic migration-refusal explanation where a more precise explanation can safely be provided.

**Classification**  
Migration compliance; refusal explanation; precision; safety qualification.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 31–35; Section 36 and later Migration Receipt requirements are excluded.
- No migration protocol, transfer transport, synchronisation algorithm, cutover procedure, charging amount or refusal code is selected.
- Transitional redirection remains qualified by support, and refusal precision remains qualified by safe provision.
- Possible migration-refusal reasons remain non-normative examples and are not converted into an exhaustive permission or refusal set.

## Numbering verification

- Previous endpoint: `REM-12-081`.
- Current range: `REM-12-082` through `REM-12-090`.
- Nine identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All operational-migration components, source duties, destination duties, charging controls and refusal-explanation controls remain represented.
- Charge permission remains separate from mandatory disclosure and the lock-in-penalty prohibition.

## Normative-language verification

- Migration support remains operational rather than export-only.
- Source and destination responsibilities retain their complete source-derived duty sets.
- Technical impossibility cannot be used as a retention mechanism.
- Migration charges remain limited to reasonable, source-listed circumstances and cannot create artificial lock-in.
- Refusal explanations remain specific where specificity can safely be provided.

## Non-normative verification

- Section 35’s examples—legal prohibition, invalid authority, unresolved Identity compromise, destination incompatibility, active Repository fork, unavailable encryption key and temporary infrastructure failure—remain illustrative possible reasons.
- The literal “Migration unavailable” text remains an example of an insufficient generic refusal, not a prescribed response string.

## Editorial verification

- Repository, Blob, Schema, Identity Document, Migration Snapshot Head and Repository Head terminology follows established capitalisation.
- “Where supported,” “reasonable,” “lawful” and “safely” qualifications remain intact.
- No unsupported migration algorithm, mandatory refusal ground or charging entitlement has been added.
