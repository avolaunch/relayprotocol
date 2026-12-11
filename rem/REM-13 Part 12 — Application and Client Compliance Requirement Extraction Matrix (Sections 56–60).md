# REM-13 Part 12 — Application and Client Compliance Requirement Extraction Matrix (Sections 56–60)

## Document status

**Canonical editorial extraction**

This document extracts protocol requirements from Sections 56–60 of `design-notes/13-application-and-client-compliance-model.md`.

The authoritative design source remains the sole normative source. This part continues the REM-13 sequence from `REM-13-151`.

---

## Extraction scope

This part covers offline operation, post-migration reconnection, cache classification and freshness, and deletion handling under declared retention policy.

Requirement identifiers continue at `REM-13-152`.

---

## REM-13-152 — Offline change permission

**Source**  
Section 56 permits a local-first or offline Application to allow changes without an active connection.

**Requirement**  
A local-first or offline Application **MAY** allow changes without an active connection.

**Classification**  
Offline support; local-first Application; disconnected change; permission.

---

## REM-13-153 — Offline-state distinctions

**Source**  
Section 56 lists state categories an offline-capable Application must distinguish.

**Requirement**  
A local-first or offline Application **MUST** distinguish:

1. local-only state;
2. queued operations;
3. Repository-accepted state; and
4. conflicts.

**Classification**  
Offline support; local state; queued operation; Repository acceptance; conflict.

---

## REM-13-154 — No offline canonical-publication implication

**Source**  
Section 56 prohibits implying successful canonical publication while offline.

**Requirement**  
An Application **MUST NOT** imply successful canonical publication while offline.

**Classification**  
Offline support; canonical publication; representation; prohibition.

---

## REM-13-155 — Post-migration Application reconnection

**Source**  
Section 57 lists actions an Application must take after Provider migration.

**Requirement**  
After Provider migration, an Application **MUST**:

1. refresh identity resolution;
2. verify the new Identity Document;
3. identify the new service endpoints;
4. validate its continuing Permission Grant;
5. obtain new Provider-issued credentials;
6. re-establish Event subscriptions; and
7. resume from the migration boundary.

**Classification**  
Provider migration; identity resolution; Identity Document; endpoint; Permission Grant; credential; Event subscription; migration boundary.

---

## REM-13-156 — No permanent binding to cached Provider URL

**Source**  
Section 57 prohibits permanently binding the user to a cached Provider URL.

**Requirement**  
An Application **MUST NOT** bind the user permanently to a cached Provider URL.

**Classification**  
Provider migration; cached URL; user binding; prohibition.

---

## REM-13-157 — Recommended cache classifications

**Source**  
Section 58 recommends distinguishing five cache and Record categories.

**Requirement**  
Applications **SHOULD** distinguish:

1. temporary cache;
2. offline working copy;
3. retained external copy;
4. derived index; and
5. canonical Relay Record.

**Classification**  
Cache classification; offline copy; external retention; derived index; canonical Record.

---

## REM-13-158 — No interchangeable cache-category representation

**Source**  
Section 58 prohibits representing the five cache categories interchangeably.

**Requirement**  
Temporary cache, offline working copy, retained external copy, derived index and canonical Relay Record **MUST NOT** be represented interchangeably.

**Classification**  
Cache classification; state representation; prohibition.

---

## REM-13-159 — Recommended cached-Record metadata

**Source**  
Section 59 lists metadata cached Records should retain.

**Requirement**  
Cached Records **SHOULD** retain:

1. Record URI;
2. observed version;
3. retrieval time; and
4. source Repository Head where relevant.

**Classification**  
Cache freshness; Record URI; version; retrieval time; Repository Head.

---

## REM-13-160 — Risk- and expectation-based cache refresh

**Source**  
Section 59 recommends refreshing according to risk and user expectations.

**Requirement**  
An Application **SHOULD** refresh cached Records according to risk and user expectations.

**Classification**  
Cache freshness; risk; user expectation; refresh recommendation.

---

## REM-13-161 — Declared retention policy after canonical deletion

**Source**  
Section 60 requires an Application to follow its declared retention policy after receiving or discovering canonical deletion.

**Requirement**  
After receiving or discovering canonical deletion, an Application **MUST** follow its declared retention policy.

**Classification**  
Canonical deletion; retention policy; mandatory handling.

---

## REM-13-162 — Recommended deletion-response actions

**Source**  
Section 60 lists actions an Application should take after canonical deletion.

**Requirement**  
After receiving or discovering canonical deletion, an Application **SHOULD**:

1. remove the Record from active views;
2. stop distributing it;
3. update indexes;
4. retain only permitted metadata; and
5. disclose legal or archival exceptions.

**Classification**  
Canonical deletion; active view; distribution; index; metadata; legal exception; archival exception.

---

# Editorial QA record

## Scope verification

- Source content is limited to Sections 56–60; Section 61 and later visibility-change requirements are excluded.
- No offline merge algorithm, migration credential flow, cache duration, refresh interval or deletion-retention period is selected.
- Provider-issued credential replacement remains scoped to post-migration reconnection.

## Numbering verification

- Previous endpoint: `REM-13-151`.
- Current range: `REM-13-152` through `REM-13-162`.
- Eleven identifiers are continuous, unique and source ordered.

## Traceability verification

- Every entry contains **Source**, **Requirement** and **Classification**.
- All four offline states, seven migration actions, five cache categories, four cached-Record fields and five deletion-response actions remain represented.
- Offline support, migration, caching and deletion remain separate concerns.

## Normative-language verification

- Offline changes remain permitted while state distinction and publication accuracy remain mandatory.
- All seven post-migration actions remain mandatory.
- Cache classification and freshness retain SHOULD strength.
- Cache categories cannot be represented interchangeably.
- Declared retention policy remains binding after canonical deletion.
- Detailed deletion-response actions retain SHOULD strength.

## Non-normative verification

- No example state label, URL, cache technology or retention mechanism becomes mandatory.

## Editorial verification

- “Continuing” remains attached to Permission Grant validation.
- “Where relevant” remains attached to source Repository Head retention.
- Refresh remains calibrated to both risk and user expectations.
- Legal and archival exceptions remain disclosed rather than silently discarded.
