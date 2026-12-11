# REM-12 Part 15 — Provider Compliance Requirement Extraction Matrix (Sections 71–75)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 71–75 of `design-notes/12-provider-compliance-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-12 sequence from `REM-12-159`.

---

## Extraction scope

This part covers optional-processing authorisation, service-status accuracy, read-only failure handling, backup and recovery, profile-specific performance thresholds and data-loss disclosure.

Requirement identifiers continue at `REM-12-160`.

---

## REM-12-160 — Optional-processing declaration and authorisation

**Source**  
Section 71 states that optional services must be separately declared and authorised where required.

**Requirement**  
An optional Provider service **MUST** be separately declared and authorised where required.

**Classification**  
Privacy compliance; optional processing; declaration; authorisation.

---

## REM-12-161 — Meaningful declared-role service status

**Source**  
Section 72 states that the Provider must expose meaningful service status for its declared roles.

**Requirement**  
A Provider **MUST** expose meaningful service status for its declared roles.

**Classification**  
Operational compliance; service status; declared role; disclosure.

---

## REM-12-162 — No unavailable-Repository Identity erasure

**Source**  
Section 72 states that the Provider must not represent an unavailable Repository as a nonexistent Identity.

**Requirement**  
A Provider **MUST NOT** represent an unavailable Repository as a nonexistent Identity.

**Classification**  
Operational compliance; unavailable Repository; Identity continuity; prohibition.

---

## REM-12-163 — Read-only preference during partial failure

**Source**  
Section 73 states that, when possible, a Provider experiencing partial failure should prefer read-only operation over serving inconsistent writes.

**Requirement**  
When possible, a Provider experiencing partial failure **SHOULD** prefer read-only operation over serving inconsistent writes.

**Classification**  
Operational compliance; partial failure; read-only operation; qualified recommendation.

---

## REM-12-164 — Clearly identified Repository Head during read-only operation

**Source**  
Section 73 states that the Repository Head must remain clearly identified.

**Requirement**  
During read-only operation, the Repository Head **MUST** remain clearly identified.

**Classification**  
Operational compliance; read-only operation; Repository Head; identification.

---

## REM-12-165 — Full Relay Provider backup and recovery process

**Source**  
Section 74 states that a Full Relay Provider must maintain a documented backup and recovery process.

**Requirement**  
A Full Relay Provider **MUST** maintain a documented backup and recovery process.

**Classification**  
Operational compliance; Full Relay Provider; backup; recovery.

---

## REM-12-166 — Backup and recovery process content

**Source**  
Section 74 lists matters the backup and recovery process should define.

**Requirement**  
A Full Relay Provider’s backup and recovery process **SHOULD** define:

1. backup frequency;
2. verification;
3. geographic or infrastructure separation;
4. recovery-point objectives;
5. recovery-time objectives;
6. user-held recovery-export support; and
7. test frequency.

**Classification**  
Operational compliance; backup process; recovery process; recommended content.

---

## REM-12-167 — Profile-specific recovery performance thresholds

**Source**  
Section 74 states that exact performance thresholds may be profile-specific.

**Requirement**  
Exact backup and recovery performance thresholds **MAY** be profile-specific.

**Classification**  
Operational compliance; performance threshold; profile qualification; permission.

---

## REM-12-168 — Accepted-data loss disclosure

**Source**  
Section 75 lists information the Provider must disclose if accepted Repository data is lost.

**Requirement**  
If a Provider loses accepted Repository data, it **MUST** disclose:

1. the last verified Repository Head;
2. the affected Commit range;
3. affected Blobs;
4. the recovery source;
5. restoration status; and
6. possible migration consequences.

**Classification**  
Operational compliance; data loss; accepted Repository data; disclosure.

---

## REM-12-169 — No silent incomplete rollback presentation

**Source**  
Section 75 states that the Provider must not silently restore an older state and present it as complete.

**Requirement**  
A Provider **MUST NOT** silently restore an older Repository state and present it as complete.

**Classification**  
Operational compliance; restoration; completeness claim; prohibition.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 71–75; Section 76 and later shutdown-plan requirements are excluded.
- No optional-service category, service-state vocabulary, failure-detection method, backup schedule, recovery objective, performance threshold or restoration process is selected.
- Read-only preference remains qualified by possibility and retains source-level **SHOULD** strength.
- Exact performance thresholds remain expressly profile-specific rather than globally fixed.

## Numbering verification

- Previous endpoint: `REM-12-159`.
- Current range: `REM-12-160` through `REM-12-169`.
- Ten identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All optional-processing, service-status, read-only, backup, recovery and data-loss controls remain represented.
- Mandatory backup-process existence remains separate from recommended process content and profile-specific thresholds.

## Normative-language verification

- Optional services remain separately declared and authorised where required.
- Repository unavailability does not erase Identity existence.
- Partial failure prefers read-only safety where possible while preserving a clearly identified Repository Head.
- Full Relay Providers maintain documented backup and recovery processes.
- Accepted-data loss is disclosed and older incomplete states are not silently presented as complete.

## Non-normative verification

- Recommendations, advertising, analytics, AI assistance, public indexing, training and cross-service personalisation remain illustrative optional-service examples.
- Available, degraded, read-only, migrating, suspended, unavailable, retiring and terminated remain illustrative possible service states.
- No illustrative backup or restoration implementation has been introduced.

## Editorial verification

- Provider, Relay, Repository, Identity, Repository Head, Full Relay Provider, Commit and Blob terminology follows established capitalisation.
- “Where required,” “meaningful,” “when possible,” “should define,” and profile-specific qualifications remain intact.
- No unsupported service-state vocabulary, recovery target or backup frequency has been added.
