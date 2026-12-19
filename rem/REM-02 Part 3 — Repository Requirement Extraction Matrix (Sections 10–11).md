# REM-02 — Repository Requirement Extraction Matrix
## Part 3 — Record Lifecycle & Immutable History (Sections 10–11)

**Editorial Programme:** EA-05 — Normative Requirements Audit  
**Subsystem:** Repository  
**Source Document:** *Relay Protocol v0.1 — Repository Model*  
**Status:** Founder Review Draft  
**Archive note:** Reconstructed from the original message archive; this historical draft has not yet passed the current source-alignment review.

---

# Purpose

This extraction matrix captures every editorial requirement contained within **Sections 10–11** of the Repository Model.

These sections define how records evolve throughout their lifetime while preserving an immutable repository history. They establish the distinction between modifying the current state of a record and preserving the historical evidence of that modification.

---

# Repository Requirement Extraction Matrix

| RREM ID | Repository Section | Requirement Summary | Requirement Type | Normative Intent | Related Identity Requirements | Related Invariants | Editorial Notes |
|----------|--------------------|---------------------|------------------|------------------|-------------------------------|-------------------|-----------------|
| **RREM-0061** | 10. Record Lifecycle | Every Record follows a defined lifecycle within the Repository. | Constitutional | MUST | — | CI-08 | Establishes lifecycle as a protocol concept. |
| **RREM-0062** | 10. Record Lifecycle | Record creation results in a new logical Record. | Behavioural | MUST | — | CI-08 | Initial lifecycle event. |
| **RREM-0063** | 10. Record Lifecycle | Record modification creates a new version rather than replacing history. | Behavioural | MUST | — | CI-08 | Preserves historical continuity. |
| **RREM-0064** | 10. Record Lifecycle | Record updates preserve the logical identity of the Record. | Behavioural | MUST | — | CI-05 | Identity persists across revisions. |
| **RREM-0065** | 10. Record Lifecycle | Record deletion is represented as a lifecycle event rather than silent removal. | Behavioural | MUST | — | CI-08 | Maintains auditability. |
| **RREM-0066** | 10. Record Lifecycle | Record restoration preserves the original logical Record identity. | Behavioural | MUST | — | CI-05 | Restoration is not recreation. |
| **RREM-0067** | 10. Record Lifecycle | Record lifecycle transitions are recorded within repository history. | Behavioural | MUST | — | CI-08 | Complete lifecycle traceability. |
| **RREM-0068** | 10. Record Lifecycle | Lifecycle operations are independently verifiable. | Behavioural | MUST | REL-ID-065 | CI-08 | Supports independent validation. |
| **RREM-0069** | 10. Record Lifecycle | Repository implementations distinguish current Record state from historical Record state. | Architectural | MUST | — | CI-08 | Separation of present and history. |
| **RREM-0070** | 10. Record Lifecycle | Lifecycle behaviour remains consistent across compliant providers. | Compliance | MUST | REL-ID-078 | CI-03 | Provider-neutral behaviour. |
| **RREM-0071** | 11. Immutable History | Repository history is append-only. | Constitutional | MUST | — | CI-08 | Foundational audit principle. |
| **RREM-0072** | 11. Immutable History | Historical entries are preserved after Record modification. | Behavioural | MUST | — | CI-08 | Prevents history loss. |
| **RREM-0073** | 11. Immutable History | Historical entries are preserved after Record deletion. | Behavioural | MUST | — | CI-08 | Deletion does not erase history. |
| **RREM-0074** | 11. Immutable History | Historical entries remain independently verifiable. | Behavioural | MUST | REL-ID-065 | CI-08 | Long-term verification. |
| **RREM-0075** | 11. Immutable History | Repository history distinguishes historical versions from the current version. | Architectural | MUST | — | CI-08 | Version clarity. |
| **RREM-0076** | 11. Immutable History | Historical integrity is maintained across repository migration. | Behavioural | MUST | REL-ID-070 | CI-03 | Migration preserves audit history. |
| **RREM-0077** | 11. Immutable History | Historical integrity is maintained during repository export. | Behavioural | MUST | — | CI-03 | Export fidelity. |
| **RREM-0078** | 11. Immutable History | Historical records remain addressable after newer versions are created. | Behavioural | MUST | — | CI-08 | Stable historical references. |
| **RREM-0079** | 11. Immutable History | Immutable history is distinguished from provider backup or archival systems. | Architectural | MUST | — | CI-03 | Protocol history versus operational storage. |
| **RREM-0080** | 11. Immutable History | Repository history constitutes the canonical audit record of repository evolution. | Constitutional | MUST | — | CI-08 | Defines the authority of immutable history. |

---

# Editorial Summary

**Sections reviewed:** 10–11

**Repository requirements extracted:** **20**

### Requirement Classification

| Type | Count |
|------|------:|
| Constitutional | 3 |
| Architectural | 3 |
| Behavioural | 13 |
| Compliance | 1 |

---

# Editorial Notes

Sections 10–11 introduce one of the Repository Model's core constitutional principles: **the separation between mutable repository state and immutable repository history**. Records may evolve, be restored or be marked as deleted, but those lifecycle events themselves become permanent components of repository history. The repository therefore preserves both the current state of information and the verifiable history of how that state came to exist. This distinction underpins later sections covering commits, provenance, migration and compliance.
